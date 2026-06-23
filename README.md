
// ===== backend/server.js =====
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");
const http = require("http");
const { Server } = require("socket.io");

const app = express();
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: "*" } });

app.use(cors());
app.use(express.json());

// MongoDB model
mongoose.connect("mongodb://localhost:27017/analytics", {
  useNewUrlParser: true,
  useUnifiedTopology: true,
});
const DataSchema = new mongoose.Schema({
  label: String,
  value: Number,
  createdAt: { type: Date, default: Date.now },
});
const Data = mongoose.model("Data", DataSchema);

// API routes
app.get("/api/data", async (_, res) => res.json(await Data.find()));
app.post("/api/data", async (req, res) => {
  const newData = new Data(req.body);
  await newData.save();
  io.emit("newData", newData);
  res.json(newData);
});

server.listen(5000, () => console.log("Backend running on 5000"));

// ===== frontend/src/App.js =====
import React, { useEffect, useState } from "react";
import Chart from "./Chart";
import { io } from "socket.io-client";
const socket = io("http://localhost:5000");

function App() {
  const [data, setData] = useState([]);
  const [label, setLabel] = useState("");
  const [value, setValue] = useState("");

  useEffect(() => {
    fetch("http://localhost:5000/api/data")
      .then(res => res.json())
      .then(setData);
    socket.on("newData", entry => setData(prev => [...prev, entry]));
    return () => socket.off("newData");
  }, []);

  const addData = async () => {
    await fetch("http://localhost:5000/api/data", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ label, value: Number(value) }),
    });
    setLabel(""); setValue("");
  };

  return (
    <div style={{ padding: 20 }}>
      <h2>Real-Time Analytics Dashboard</h2>
      <input value={label} onChange={e => setLabel(e.target.value)} placeholder="Label"/>
      <input value={value} onChange={e => setValue(e.target.value)} type="number" placeholder="Value"/>
      <button onClick={addData}>Add</button>
      <Chart data={data}/>
    </div>
  );
}
export default App;

// ===== frontend/src/Chart.js =====
import React from "react";
import { Bar, Line } from "react-chartjs-2";
import { Chart as ChartJS } from "chart.js/auto";

export default function Chart({ data }) {
  const labels = data.map(d => d.label);
  const values = data.map(d => d.value);
  return (
    <div style={{ display: "flex", gap: 30 }}>
      <div style={{ width: "45%" }}>
        <Bar data={{ labels, datasets:[{label:"Values",data:values,backgroundColor:"rgba(75,192,192,0.6)"}] }}/>
      </div>
      <div style={{ width: "45%" }}>
        <Line data={{ labels, datasets:[{label:"Trend",data:values,borderColor:"rgba(153,102,255,0.8)",fill:false}] }}/>
      </div>
    </div>
  );
}

// ===== frontend/src/index.js =====
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
ReactDOM.createRoot(document.getElementById("root")).render(<App />);
