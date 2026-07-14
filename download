@tailwind base;
@tailwind components;
@tailwind utilities;

:root {
  --color-bg: #030712;
  --color-primary: #00F5FF;
  --color-secondary: #7B2FF7;
  --color-accent: #3B82F6;
  --color-glass: rgba(255, 255, 255, 0.08);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Poppins', sans-serif;
  background-color: var(--color-bg);
  color: white;
  overflow-x: hidden;
}

/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 6px;
}

::-webkit-scrollbar-track {
  background: var(--color-bg);
}

::-webkit-scrollbar-thumb {
  background: linear-gradient(180deg, var(--color-primary), var(--color-secondary));
  border-radius: 3px;
}

::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(180deg, var(--color-secondary), var(--color-accent));
}

/* Glassmorphism */
.glass {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.glass-card {
  background: rgba(255, 255, 255, 0.03);
  backdrop-filter: blur(30px);
  -webkit-backdrop-filter: blur(30px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.glass-card:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: var(--color-primary);
  box-shadow: 0 0 40px rgba(0, 245, 255, 0.15), inset 0 0 20px rgba(0, 245, 255, 0.05);
  transform: translateY(-5px);
}

/* Neon Effects */
.neon-text {
  text-shadow:
    0 0 5px var(--color-primary),
    0 0 10px var(--color-primary),
    0 0 20px var(--color-primary),
    0 0 40px var(--color-primary);
}

.neon-border {
  border: 1px solid var(--color-primary);
  box-shadow:
    0 0 5px var(--color-primary),
    0 0 10px var(--color-primary),
    inset 0 0 5px rgba(0, 245, 255, 0.1);
}

.neon-glow {
  filter: drop-shadow(0 0 15px var(--color-primary));
}

/* Gradient Text */
.gradient-text {
  background: linear-gradient(135deg, var(--color-primary), var(--color-secondary), var(--color-accent));
  background-size: 200% 200%;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: gradient 5s ease infinite;
}

.gradient-text-alt {
  background: linear-gradient(90deg, var(--color-primary), var(--color-secondary));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* Cyberpunk Grid */
.cyber-grid {
  background-image:
    linear-gradient(rgba(0, 245, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 245, 255, 0.03) 1px, transparent 1px);
  background-size: 50px 50px;
}

/* Particle Background */
.particles-bg {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  pointer-events: none;
  z-index: 0;
}

/* Holographic Effect */
.holographic {
  background: linear-gradient(
    135deg,
    rgba(0, 245, 255, 0.1) 0%,
    rgba(123, 47, 247, 0.1) 50%,
    rgba(59, 130, 246, 0.1) 100%
  );
  animation: holographic 8s ease infinite;
}

@keyframes holographic {
  0%, 100% { opacity: 0.5; }
  50% { opacity: 1; }
}

/* Floating Animation */
.floating {
  animation: floating 6s ease-in-out infinite;
}

@keyframes floating {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-20px); }
}

/* Pulse Glow */
.pulse-glow {
  animation: pulseGlow 2s ease-in-out infinite;
}

@keyframes pulseGlow {
  0%, 100% {
    box-shadow: 0 0 20px var(--color-primary), 0 0 40px transparent;
  }
  50% {
    box-shadow: 0 0 40px var(--color-primary), 0 0 80px var(--color-primary);
  }
}

/* Lens Flare */
.lens-flare {
  position: absolute;
  width: 200px;
  height: 200px;
  background: radial-gradient(circle, rgba(0, 245, 255, 0.3) 0%, transparent 70%);
  pointer-events: none;
  filter: blur(1px);
  animation: lensFlare 4s ease-in-out infinite;
}

@keyframes lensFlare {
  0%, 100% { opacity: 0.3; transform: scale(1); }
  50% { opacity: 0.6; transform: scale(1.2); }
}

/* Energy Ring */
.energy-ring {
  border: 2px solid transparent;
  border-radius: 50%;
  animation: energyRing 3s linear infinite;
}

@keyframes energyRing {
  0% {
    border-color: var(--color-primary);
    box-shadow: 0 0 10px var(--color-primary), inset 0 0 10px var(--color-primary);
    opacity: 1;
  }
  50% {
    border-color: var(--color-secondary);
    box-shadow: 0 0 20px var(--color-secondary), inset 0 0 20px var(--color-secondary);
  }
  100% {
    border-color: var(--color-primary);
    box-shadow: 0 0 10px var(--color-primary), inset 0 0 10px var(--color-primary);
  }
}

/* Scan Line Effect */
.scan-line::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--color-primary), transparent);
  animation: scanLine 3s linear infinite;
}

@keyframes scanLine {
  0% { top: 0; opacity: 1; }
  100% { top: 100%; opacity: 0; }
}

/* Data Stream */
.data-stream {
  position: relative;
  overflow: hidden;
}

.data-stream::after {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(0, 245, 255, 0.1), transparent);
  animation: dataStream 2s linear infinite;
}

@keyframes dataStream {
  0% { left: -100%; }
  100% { left: 100%; }
}

/* Glitch Effect */
.glitch {
  position: relative;
}

.glitch::before,
.glitch::after {
  content: attr(data-text);
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}

.glitch::before {
  animation: glitch-1 0.5s infinite linear alternate-reverse;
  color: var(--color-primary);
  z-index: -1;
}

.glitch::after {
  animation: glitch-2 0.5s infinite linear alternate-reverse;
  color: var(--color-secondary);
  z-index: -2;
}

@keyframes glitch-1 {
  0% { clip-path: inset(20% 0 60% 0); transform: translate(-2px, 2px); }
  20% { clip-path: inset(60% 0 20% 0); transform: translate(2px, -2px); }
  40% { clip-path: inset(40% 0 40% 0); transform: translate(-2px, 0); }
  60% { clip-path: inset(80% 0 5% 0); transform: translate(0, 2px); }
  80% { clip-path: inset(10% 0 70% 0); transform: translate(2px, 0); }
  100% { clip-path: inset(50% 0 30% 0); transform: translate(-2px, -2px); }
}

@keyframes glitch-2 {
  0% { clip-path: inset(60% 0 20% 0); transform: translate(2px, -2px); }
  20% { clip-path: inset(20% 0 60% 0); transform: translate(-2px, 2px); }
  40% { clip-path: inset(80% 0 5% 0); transform: translate(0, -2px); }
  60% { clip-path: inset(40% 0 40% 0); transform: translate(-2px, 0); }
  80% { clip-path: inset(50% 0 30% 0); transform: translate(2px, 2px); }
  100% { clip-path: inset(10% 0 70% 0); transform: translate(0, 2px); }
}

/* Button Magnetic */
.btn-magnetic {
  position: relative;
  overflow: hidden;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.btn-magnetic::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s ease;
}

.btn-magnetic:hover::before {
  left: 100%;
}

.btn-magnetic:hover {
  transform: scale(1.05);
  box-shadow: 0 0 30px var(--color-primary);
}

/* Progress Ring */
.progress-ring-circle {
  transition: stroke-dashoffset 1.5s cubic-bezier(0.4, 0, 0.2, 1);
  transform: rotate(-90deg);
  transform-origin: 50% 50%;
}

/* Scroll Reveal */
.reveal {
  opacity: 0;
  transform: translateY(50px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Loading Screen */
.loading-screen {
  position: fixed;
  inset: 0;
  background: var(--color-bg);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
  transition: opacity 0.5s ease, visibility 0.5s ease;
}

.loading-screen.hidden {
  opacity: 0;
  visibility: hidden;
}

/* Cursor Effects */
.cursor-glow {
  position: fixed;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(0, 245, 255, 0.5), transparent 70%);
  pointer-events: none;
  z-index: 9998;
  transform: translate(-50%, -50%);
  mix-blend-mode: screen;
  transition: transform 0.1s ease;
}

.cursor-spotlight {
  position: fixed;
  width: 600px;
  height: 600px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(0, 245, 255, 0.03) 0%, transparent 70%);
  pointer-events: none;
  z-index: 1;
  transform: translate(-50%, -50%);
}

/* Input Effects */
.cyber-input {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: all 0.3s ease;
}

.cyber-input:focus {
  border-color: var(--color-primary);
  box-shadow: 0 0 20px rgba(0, 245, 255, 0.3);
  outline: none;
}

/* Timeline */
.timeline-dot {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--color-primary);
  box-shadow: 0 0 20px var(--color-primary);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% {
    box-shadow: 0 0 20px var(--color-primary);
  }
  50% {
    box-shadow: 0 0 40px var(--color-primary), 0 0 60px var(--color-primary);
  }
}

/* Floating Cards */
.floating-card {
  transform-style: preserve-3d;
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.floating-card:hover {
  transform: rotateY(10deg) rotateX(5deg) translateZ(20px);
}

/* Gradient Animation */
@keyframes gradient {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

/* Counter Animation */
.counter-animate {
  font-variant-numeric: tabular-nums;
}

/* Carousel */
.carousel-3d {
  perspective: 1000px;
}

.carousel-3d-item {
  transform-style: preserve-3d;
  transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Selection */
::selection {
  background: var(--color-primary);
  color: var(--color-bg);
}

/* Focus */
*:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}

/* Canvas Container */
.canvas-container {
  position: absolute;
  inset: 0;
  z-index: 0;
}

/* Section Padding */
.section-padding {
  padding-top: 100px;
  padding-bottom: 100px;
}

@media (min-width: 768px) {
  .section-padding {
    padding-top: 150px;
    padding-bottom: 150px;
  }
}

/* Text Gradient Animation */
.text-gradient-animate {
  background: linear-gradient(90deg, var(--color-primary), var(--color-secondary), var(--color-accent), var(--color-primary));
  background-size: 300% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: textGradient 5s ease infinite;
}

@keyframes textGradient {
  0%, 100% { background-position: 0% center; }
  50% { background-position: 100% center; }
}

/* Nebula Effect */
.nebula {
  position: absolute;
  border-radius: 50%;
  filter: blur(100px);
  opacity: 0.3;
  animation: nebulaMove 15s ease-in-out infinite;
}

@keyframes nebulaMove {
  0%, 100% { transform: scale(1) translate(0, 0); }
  33% { transform: scale(1.1) translate(30px, -20px); }
  66% { transform: scale(0.9) translate(-20px, 30px); }
}

/* Energy Wave */
.energy-wave {
  position: absolute;
  border: 2px solid var(--color-primary);
  border-radius: 50%;
  opacity: 0;
  animation: energyWave 3s ease-out infinite;
}

@keyframes energyWave {
  0% {
    transform: scale(0.5);
    opacity: 0.8;
  }
  100% {
    transform: scale(2);
    opacity: 0;
  }
}

/* Hologram Scanlines */
.hologram-scanlines {
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    rgba(0, 245, 255, 0.03) 2px,
    rgba(0, 245, 255, 0.03) 4px
  );
}

/* Typing Effect */
.typing-effect {
  overflow: hidden;
  border-right: 2px solid var(--color-primary);
  white-space: nowrap;
  animation: typing 3s steps(40, end), blink 0.5s step-end infinite alternate;
}

@keyframes typing {
  from { width: 0; }
  to { width: 100%; }
}

@keyframes blink {
  50% { border-color: transparent; }
}
