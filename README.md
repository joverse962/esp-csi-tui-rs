<h1 align="center"> ESP-CSI-TUI-RS | <picture> <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/rust/white"> <img alt="Rust" width=40 align="center" src="https://cdn.simpleicons.org/rust/Black"> </picture> </h1>

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-red?style=flat-square&logo=espressif&logoColor=white" alt="ESP32" />
  <img src="https://img.shields.io/badge/Rust-orange?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Ratatui-blue?style=flat-square&logo=linux&logoColor=white" alt="Ratatui" />
  <img src="https://img.shields.io/badge/Embedded-black?style=flat-square&logo=c&logoColor=white" alt="Embedded" />
  <img src="https://img.shields.io/badge/Networking-WiFi-blueviolet?style=flat-square" alt="Networking" />
</p>

<blockquote align="center">
  A zero-latency, memory-safe terminal interface for visualizing Wi-Fi Channel State Information (CSI) using Rust and ESP32.
</blockquote>

<br>
<h1 >Project Page: </h1> <a href="https://joverse.netlify.app/tui/">LINK</a>

<br>
<img align="right" width="150" src="https://github.com/Abdullah-Alawad/imgs/blob/main/esp.png?raw=true">

### About the Project

This project replaces heavy Python/C++ frameworks with a **Rust-based** solution that runs directly in the terminal. It leverages the **ESP32** to capture high-frequency CSI packets, allowing you to "see" the texture of a room by analyzing how Wi-Fi signals bounce off objects and people.

It features a rich **TUI (Terminal User Interface)** for real-time monitoring and integrates with **Rerun.io** for 3D visualization.

<h3>🛠️ Tech Stack</h3>

<ul>
  <li>
    <img width="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg"> 
    <strong>Rust</strong>: Memory-safe systems programming for the core logic and serial communication.
  </li>
  <li>
    <img width="20" src="https://raw.githubusercontent.com/ratatui-org/ratatui/main/assets/logo.png"> 
    <strong>Ratatui</strong>: The underlying framework for building the rich Terminal User Interface.
  </li>
  <li>
    <img width="20" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/embeddedc/embeddedc-original.svg"> 
    <strong>ESP32</strong>: Hardware target. Supports Sniffer, Station, and AP modes.
  </li>
  <li>
    <img width="20" src="https://github.com/Abdullah-Alawad/imgs/blob/main/rerunIcon.png?raw=true">
    <strong>Rerun.io</strong>: High-performance visualizer for streaming 3D waterfall data.
  </li>
</ul>

<h3>⚙️ Usage & Commands</h3>

<ul>
  <li>In the <strong>root</strong> folder, you can find the Cargo configuration.</li>
  <li>Ensure you have the <code>esp32</code> toolchain installed and connected with a serial port to the device.</li>
</ul>

<pre><code>&gt; cargo run
</code></pre>

<h3>📡 Hardware & Parts</h3>

<p>The system leverages the ESP32 to capture CSI packets. Depending on your mission profile, you can attach a directional antenna or camera module for sensor fusion.</p>

<p align="center">
  <img src="https://github.com/Abdullah-Alawad/imgs/blob/main/esp.png?raw=true" height="200" alt="ESP32 Module" style="border-radius: 10px; margin-right: 10px;">
  <img src="https://github.com/Abdullah-Alawad/imgs/blob/main/cam1.jpg?raw=true" height="200" alt="ESP32 Camera Setup" style="border-radius: 10px; margin-left: 10px;">
</p>

<h3>📸 Feature Gallery</h3>

<table>
  <tr>
    <td width="50%">
      <h4 align="center">Configuration Settings</h4>
      <p align="center">Set operation protocols, target specific SSIDs, configure packet injection rates, and toggle hardware flags before initialization.</p>
      <img src="https://github.com/Abdullah-Alawad/imgs/blob/main/settings.png?raw=true" alt="Settings">
    </td>
    <td width="50%">
      <h4 align="center">Live Dashboard</h4>
      <p align="center">Real-time command center showing Signal Strength (RSSI), Packet Jitter, Noise Floor, and a scrolling Waterfall Heatmap of channel activity.</p>
      <img src="https://github.com/Abdullah-Alawad/imgs/blob/main/tui3.png?raw=true" alt="Live Dashboard">
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h4 align="center">Signal Time-Series</h4>
      <p align="center">Multi-device tracking showing amplitude waves over time. Useful for comparing signal stability across different clients.</p>
      <img src="https://github.com/Abdullah-Alawad/imgs/blob/main/tui1.png?raw=true" alt="Time Series">
    </td>
    <td width="50%">
      <h4 align="center">Monitor Wizard</h4>
      <p align="center">Interactive step-by-step wizard to filter incoming traffic by Device MAC, specific Packet IDs, and Subcarrier indexes.</p>
      <img src="https://github.com/Abdullah-Alawad/imgs/blob/main/tui2.png?raw=true" alt="Monitor Wizard">
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h4 align="center">Packet Inspector</h4>
      <p align="center">Micro-analysis of individual packets. View sparklines for all 64 subcarriers simultaneously to detect micro-movements.</p>
      <img src="https://github.com/Abdullah-Alawad/imgs/blob/main/tui4.png?raw=true" alt="Packet Inspector">
    </td>
    <td width="50%">
      <h4 align="center">CIR Analysis</h4>
      <p align="center">Channel Impulse Response visualization. Analyze signal reflections and time-of-flight with real-time Hanning windowing and clutter removal filters.</p>
      <img src="https://github.com/Abdullah-Alawad/imgs/blob/main/cir.png?raw=true" alt="CIR Analysis">
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h4 align="center">Rerun Visualization</h4>
      <p align="center">External Rerun.io integration for 3D waterfall plots, camera fusion, and advanced telemetry replay.</p>
      <img src="https://github.com/Abdullah-Alawad/imgs/blob/main/rerun.png?raw=true" alt="Rerun Viz">
    </td>
    <td width="50%">
      <h4 align="center">User Manual</h4>
      <p align="center">Built-in theory guide and keyboard shortcut reference to help operators navigate the terminal interface efficiently.</p>
      <img src="https://github.com/Abdullah-Alawad/imgs/blob/main/guide.png?raw=true" alt="User Manual">
    </td>
  </tr>
</table>
