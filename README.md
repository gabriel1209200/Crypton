// tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
}

/* src/index.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

// src/index.js
import React from "react";
import ReactDOM from "react-dom/client";
import "./index.css";
import App from "./App";
import { BrowserRouter } from "react-router-dom";

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);

// src/App.jsx
import React from "react";
import { Routes, Route } from "react-router-dom";
import Navbar from "./components/Navbar";
import Footer from "./components/Footer";
import Home from "./pages/Home";
import Charts from "./pages/Charts";
import News from "./pages/News";

function App() {
  return (
    <div className="bg-gray-900 text-white min-h-screen flex flex-col">
      <Navbar />
      <div className="flex-grow">
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/charts" element={<Charts />} />
          <Route path="/news" element={<News />} />
        </Routes>
      </div>
      <Footer />
    </div>
  );
}

export default App;

// src/components/Navbar.jsx
import React from "react";
import { Link } from "react-router-dom";

function Navbar() {
  return (
    <nav className="bg-gray-800 p-4 flex justify-between items-center">
      <div className="text-2xl font-bold">CryptoVision</div>
      <div className="space-x-4">
        <Link to="/" className="hover:text-green-400">Home</Link>
        <Link to="/charts" className="hover:text-green-400">Charts</Link>
        <Link to="/news" className="hover:text-green-400">News</Link>
      </div>
    </nav>
  );
}

export default Navbar;

// src/components/Footer.jsx
import React from "react";

function Footer() {
  return (
    <footer className="bg-gray-800 p-4 text-center">
      © 2025 CryptoVision - Educational crypto simulator
    </footer>
  );
}

export default Footer;

// src/components/Chart.jsx
import React, { useEffect, useRef } from "react";
import { createChart } from "lightweight-charts";
import axios from "axios";

function Chart({ symbol = "BTCUSDT" }) {
  const chartContainerRef = useRef();

  useEffect(() => {
    const chart = createChart(chartContainerRef.current, {
      width: chartContainerRef.current.clientWidth,
      height: 400,
      layout: { backgroundColor: "#1e1e2d", textColor: "#fff" },
      grid: { vertLines: { color: "#444" }, horzLines: { color: "#444" } },
      crosshair: { mode: 1 },
    });

    const candleSeries = chart.addCandlestickSeries();

    async function fetchData() {
      const res = await axios.get(
        `https://api.binance.com/api/v3/klines?symbol=${symbol}&interval=1m&limit=50`
      );
      const data = res.data.map(d => ({
        time: d[0] / 1000,
        open: parseFloat(d[1]),
        high: parseFloat(d[2]),
        low: parseFloat(d[3]),
        close: parseFloat(d[4]),
      }));
      candleSeries.setData(data);
    }

    fetchData();
    const interval = setInterval(fetchData, 5000);

    window.addEventListener("resize", () => {
      chart.applyOptions({ width: chartContainerRef.current.clientWidth });
    });

    return () => clearInterval(interval);
  }, [symbol]);

  return <div ref={chartContainerRef} className="w-full" />;
}

export default Chart;

// src/pages/Home.jsx
import React from "react";
import { Link } from "react-router-dom";

function Home() {
  return (
    <div className="p-6">
      <h1 className="text-4xl font-bold mb-4">Welcome to CryptoVision</h1>
      <p className="mb-6">Track cryptocurrency prices and charts in real time.</p>
      <Link
        to="/charts"
        className="bg-green-500 hover:bg-green-600 text-black font-bold py-2 px-4 rounded"
      >
        View Live Charts
      </Link>
    </div>
  );
}

export default Home;

// src/pages/Charts.jsx
import React from "react";
import Chart from "../components/Chart";

function Charts() {
  return (
    <div className="p-6">
      <h2 className="text-3xl font-bold mb-4">Live Candlestick Charts</h2>
      <Chart symbol="BTCUSDT" />
    </div>
  );
}

export default Charts;

// src/pages/News.jsx
import React, { useEffect, useState } from "react";
import axios from "axios";

function News() {
  const [articles, setArticles] = useState([]);

  useEffect(() => {
    async function fetchNews() {
      const res = await axios.get(
        "https://cryptopanic.com/api/v1/posts/?auth_token=YOUR_API_KEY"
      );
      setArticles(res.data.results || []);
    }
    fetchNews();
  }, []);

  return (
    <div className="p-6">
      <h2 className="text-3xl font-bold mb-4">Crypto News</h2>
      <div className="space-y-4">
        {articles.map((a, i) => (
          <a
            key={i}
            href={a.url}
            target="_blank"
            rel="noopener noreferrer"
            className="block p-4 border rounded hover:bg-gray-700"
          >
            <h3 className="font-bold">{a.title}</h3>
            <p>{a.source?.title}</p>
          </a>
        ))}
      </div>
    </div>
  );
}

export default News;

