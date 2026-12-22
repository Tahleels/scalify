<div align="center">

<img src="assets/banner.png" alt="Scalify: Learn engineering by playing it" width="100%" />

<h3>Turn engineering theory into something you can play, break and explain out loud.</h3>

<p>
  <a href="https://scalify-h1wo.onrender.com"><img src="https://img.shields.io/badge/Live%20demo-Try%20Scalify-E042FF?style=for-the-badge" alt="Live demo" /></a>
  <a href="https://youtu.be/7Oe8yEFXyeU"><img src="https://img.shields.io/badge/Watch-The%20film-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch the film" /></a>
</p>
<p>
  <img src="https://img.shields.io/badge/Powered%20by-Gemini%204-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Powered by Gemini 4" />
  <img src="https://img.shields.io/badge/Google%20DeepMind-Gemini%204%20Sprints%20Pune-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini 4 Sprints, Pune Edition" />
</p>

<a href="https://scalify-h1wo.onrender.com"><b>Live demo</b></a> ·
<a href="https://youtu.be/7Oe8yEFXyeU"><b>Film</b></a> ·
<a href="#features"><b>Features</b></a> ·
<a href="#powered-by-gemini-4"><b>Gemini 4</b></a> ·
<a href="docs/HOW_IT_WORKS.md"><b>How it works</b></a>

</div>

<br />

## The idea

Engineering students read about systems for years, but almost never get to break one.

**Scalify** turns notes, PDFs and textbook topics into labs you can play. You change a value, watch what happens, hear a mentor explain why, write the code, survive a failure drill and finally explain it out loud to **Siwi**, a small AI interviewer who asks the follow-up questions a real one would.

Built solo in 48 hours at **Gemini 4 Sprints (Pune Edition)**, presented by Google DeepMind and Google Cloud and organised by GDG Pune.

<div align="center">
  <img src="assets/demo.gif" alt="Hitting the ball in the cricket lab" width="80%" />
  <br />
  <sub>Set the bat angle and swing, hit the ball, and watch momentum carry it over the rope.</sub>
</div>

## Watch the film

<div align="center">
  <a href="https://youtu.be/7Oe8yEFXyeU">
    <img src="assets/video.png" alt="Watch the Scalify film on YouTube" width="80%" />
  </a>
  <br />
  <sub>A four-minute tour: the labs, the mentors, a live interview with Siwi and a system breaking at 250,000 requests a second.</sub>
</div>

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screens/01_learn_by_playing.jpg" alt="Concept labs" />
      <h3>Concept labs</h3>
      Four interactive simulations across physics, operating systems, economics and chemistry. Change one value and see exactly what changed.
    </td>
    <td width="50%" valign="top">
      <img src="assets/screens/04_notes_to_lab.jpg" alt="Notes to lab" />
      <h3>Notes to lab</h3>
      Upload a PDF or type a topic. Gemini 4 finds the equations and builds three missions, two mentors and a playable simulation.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screens/02_meet_siwi.jpg" alt="Siwi, the voice interviewer" />
      <h3>Siwi, the voice interviewer</h3>
      Siwi reads your code and test results, then holds a hands-free spoken interview and asks what you missed.
    </td>
    <td width="50%" valign="top">
      <img src="assets/screens/05_break_it_at_250k.jpg" alt="Failure lab" />
      <h3>Failure lab</h3>
      Overload four large-scale systems, add rate limits, queues and sandboxing, and test again.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screens/03_same_ball_less_force.jpg" alt="Results in your own numbers" />
      <h3>Results in your own numbers</h3>
      Every choice is measured. Soft hands turn a 913 N catch into a 142 N one, and the lab shows you why.
    </td>
    <td width="50%" valign="top">
      <img src="assets/screens/06_gemini_models.jpg" alt="Gemini models" />
      <h3>Four Gemini models, one job each</h3>
      One builds the lab, one coaches and teaches, one writes Siwi's questions, one judges mastery.
    </td>
  </tr>
</table>

Also included: AI mentors (a coach tells you what to change, a professor explains why), ten coding problems with hints and a judge for Python and JavaScript, mastery scores, XP, levels, daily streaks, a 52-week activity view, light and dark themes, a phone layout and reduced-motion support.

## Powered by Gemini 4

Every model has one clear job.

| Model | What it does in Scalify |
| --- | --- |
| **gemini-4-carbon** | Reads your PDF, finds the equations and writes a simulation you can play |
| **gemini-4-neon** | Answers as your coach and your professor when you ask why |
| **gemini-helium** | Writes Siwi's questions from your code and test results, and builds custom mentors |
| **gemini-decision-2** | Judges mastery from what your run actually measured |

If a Gemini call fails, a built-in engine takes over, so the lesson never stops.

## What it achieves

| | Before | After |
| --- | :---: | :---: |
| Catching a cricket ball (peak force) | 913 N | **142 N** |
| System survival under 250,000 requests a second | 14% | **85%** |
| Interview candidate's tests passing, after Siwi's questions | 6 / 7 | **7 / 7** |

## Built with

<p>
  <img src="https://img.shields.io/badge/Gemini%204-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini 4" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/ElevenLabs-000000?style=flat-square&logo=elevenlabs&logoColor=white" alt="ElevenLabs" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud" />
</p>

## Try it

Open the **[live demo](https://scalify-h1wo.onrender.com)** and click **Try the demo**. No sign-up needed.

The demo runs on a free server that sleeps when nobody is using it, so the first visit can take up to a minute to wake up.

## About this repository

This repository holds the documentation, screenshots and media for Scalify. **The source code is private.** For questions, collaboration or a walkthrough, open an issue here.

<div align="center">
  <br />
  <sub>Built by <a href="https://github.com/Tahleels">@Tahleels</a> at Gemini 4 Sprints, Pune Edition.</sub>
  <br />
  <sub>© 2026 Scalify. All rights reserved.</sub>
</div>
