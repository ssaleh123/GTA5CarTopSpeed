# GTA V Car Speed Finder

A web app that lets users find the real tested top speed of any GTA V vehicle. The app uses a **Cloudflare Worker** powered by an **OpenAI API key** to identify cars and provide accurate performance data.

## Features

- Accepts partial or misspelled GTA V car names.
- Returns official vehicle name, class, and top speed in mph and km/h.
- Powered by a Cloudflare Worker using OpenAI for reliable AI-driven lookup.
- Simple, responsive web interface.

## Usage

1. Open the app in your browser.
2. Type a GTA V car name in the input box.
3. Click **Find Top Speed**.
4. The app displays the verified car name, class, and top speed.

## Technology Stack

- HTML, CSS, JavaScript (frontend)
- Cloudflare Worker (serverless backend)
- OpenAI API (for car identification and speed verification)

## Example

Input:  
Entity XXR

Output:  
Name: Entity XXR
Class: Super
Top Speed: 136 mph (219 km/h)
