gh auth loginpkg update && pkg upgrade
pkg install bash bc#!/data/data/com.termux/files/usr/bin/bash

# TRM Policy
T=60       # Time budget in minutes
R=1        # Max retries
S=0.65     # Ship score threshold
score=0.0
retries=0
time_used=0

declare -A steps=(
  [script]=8
  [render]=15
  [post]=5
  [audit]=2
)

declare -A delta_scores=(
  [script]=0.20
  [render]=0.25
  [post]=0.10
)

fix_step="variant_post"
fix_time=6

run_step() {
  local step=$1
  local max_time=${steps[$step]}
  local delta=${delta_scores[$step]:-0}

  if (( time_used + max_time > T )); then
    echo "Skipping $step: exceeds time budget"
    return
  fi

  echo "Running $step (Δscore: $delta, time: $max_time)"
  time_used=$((time_used + max_time))
  score=$(echo "$score + $delta" | bc)
}

for step in script render post; do
  run_step $step
done

# Audit logic
if (( $(echo "$score < $S" | bc -l) && retries < R )); then
  echo "Running fix step: $fix_step"
  time_used=$((time_used + fix_time))
  score=$(echo "$score + 0.10" | bc)
  retries=$((retries + 1))
fi

echo "Final Score: $score"
echo "Time Used: $time_used min"
echo "Retries: $retries"TRM Sequencer v1.0  
⏱ Time Budget: 60 min  
🔁 Max Retries: 1  
📈 Ship Score Threshold: 0.65  

Steps:  
- script (Δ+0.20, max 8m)  
- render (Δ+0.25, max 15m)  
- post (Δ+0.10, max 5m)  
- audit (max 2m)  

Fix Logic:  
If time_used + step.max_time > T → skip to highest-leverage fix  
If score < 0.65 and retries < 1 → run fix: variant_post (max 6m)  
Else → stop + log failure reason  

QR Ritual:  
Scan to trigger sequencer with live inputs (T, R, S*)  
Auto-log: time_used, retries, score, $ outcome  
Scheduler reallocates slots to high-yield windows (> $20/day)

🔗