import express from "express";
import mongoose from "mongoose";
import WebSocket from "ws";
import crypto from "crypto";
import * as tf from "@tensorflow/tfjs-node";

const app = express();
app.use(express.json());

// ===== DB =====
await mongoose.connect(process.env.MONGO_URI || "mongodb://127.0.0.1:27017/traderscheme");

const User = mongoose.model("User", new mongoose.Schema({
  email: String,
  password: String,
  role: { type: String, default: "user" },
  token: String,
  derivToken: String
}));

// ===== AI MODEL =====
let model = tf.sequential();
model.add(tf.layers.dense({ units: 16, inputShape: [3], activation: "relu" }));
model.add(tf.layers.dense({ units: 8, activation: "relu" }));
model.add(tf.layers.dense({ units: 1, activation: "sigmoid" }));

model.compile({ optimizer: "adam", loss: "binaryCrossentropy" });

// dummy training (replace with real later)
const xs = tf.randomNormal([500,3]);
const ys = tf.randomUniform([500,1]);
await model.fit(xs, ys, { epochs: 3 });

// ===== HELPERS =====
const makeToken = () => crypto.randomBytes(16).toString("hex");

// ===== AUTH =====
async function auth(req,res,next){
  const token = req.headers.authorization;
  const user = await User.findOne({ token });
  if(!user) return res.status(401).send("Unauthorized");
  req.user = user;
  next();
}

// ===== UI =====
app.get("/", (req,res)=>{
res.send(`
<h2>TraderScheme AI (One File)</h2>

<h3>Register</h3>
<input id="r_email"><input id="r_pass">
<button onclick="reg()">Register</button>

<h3>Login</h3>
<input id="l_email"><input id="l_pass">
<button onclick="log()">Login</button>

<h3>Deriv</h3>
<input id="d_token" placeholder="Deriv Token">
<button onclick="save()">Save Token</button>

<h3>Bot</h3>
<input id="stake" placeholder="Stake">
<button onclick="start()">Start</button>
<button onclick="stop()">Stop</button>

<pre id="out"></pre>

<script>
let jwt="";

async function reg(){
 await fetch("/register",{method:"POST",headers:{"Content-Type":"application/json"},
 body:JSON.stringify({email:r_email.value,password:r_pass.value})});
 alert("ok");
}

async function log(){
 const r=await fetch("/login",{method:"POST",headers:{"Content-Type":"application/json"},
 body:JSON.stringify({email:l_email.value,password:l_pass.value})});
 const d=await r.json(); jwt=d.token; alert("logged");
}

async function save(){
 await fetch("/save",{method:"POST",headers:{
 "Content-Type":"application/json","Authorization":jwt},
 body:JSON.stringify({token:d_token.value})});
}

async function start(){
 await fetch("/start",{method:"POST",headers:{
 "Content-Type":"application/json","Authorization":jwt},
 body:JSON.stringify({stake:stake.value})});
}

async function stop(){
 await fetch("/stop",{method:"POST",headers:{"Authorization":jwt}});
}
</script>
`);
});

// ===== AUTH ROUTES =====
app.post("/register", async (req,res)=>{
  await User.create(req.body);
  res.send("ok");
});

app.post("/login", async (req,res)=>{
  const u = await User.findOne(req.body);
  if(!u) return res.status(400).send("Invalid");

  u.token = makeToken();
  await u.save();

  res.json({ token: u.token });
});

app.post("/save", auth, async (req,res)=>{
  req.user.derivToken = req.body.token;
  await req.user.save();
  res.send("saved");
});

// ===== BOT =====
let bots = {};

app.post("/start", auth, (req,res)=>{
  const ws = new WebSocket("wss://ws.derivws.com/websockets/v3?app_id=1089");

  let prices = [];
  let stake = Number(req.body.stake);

  ws.onopen = ()=>{
    ws.send(JSON.stringify({ authorize: req.user.derivToken }));
    ws.send(JSON.stringify({ ticks:"R_100", subscribe:1 }));
  };

  ws.onmessage = (msg)=>{
    const data = JSON.parse(msg.data);

    if(data.msg_type==="tick"){
      const price = data.tick.quote;
      prices.push(price);
      if(prices.length>5) prices.shift();

      if(prices.length===5){
        const input = tf.tensor2d([prices.map(p=>p%10)]);
        const prob = model.predict(input).dataSync()[0];

        if(prob>0.6){
          trade(ws, stake, "CALL");
        } else if(prob<0.4){
          trade(ws, stake, "PUT");
        }
      }
    }
  };

  bots[req.user.email]=ws;
  res.send("started");
});

function trade(ws, stake, type){
  ws.send(JSON.stringify({
    buy:1,
    price:stake,
    parameters:{
      amount:stake,
      basis:"stake",
      contract_type:type,
      currency:"USD",
      duration:1,
      duration_unit:"t",
      symbol:"R_100"
    }
  }));
}

app.post("/stop", auth, (req,res)=>{
  const bot = bots[req.user.email];
  if(bot) bot.close();
  res.send("stopped");
});

// ===== DEFAULT ADMIN =====
await User.findOneAndUpdate(
  { email:"admin@test.com" },
  { email:"admin@test.com", password:"admin123", role:"admin" },
  { upsert:true }
);

// ===== START =====
app.listen(3000, ()=>console.log("Running on 3000"));
