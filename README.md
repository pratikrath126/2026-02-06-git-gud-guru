# Git Gud Guru

**Demo:** [Will be replaced by deployment script]
**Repo:** [Will be replaced by deployment script]

## What is it?

Git Gud Guru is an AI-powered gameplay coach. In a world saturated with generic aim trainers and repetitive drills, Git Gud Guru provides personalized, actionable feedback on *your* actual gameplay decisions.

Stop wondering *why* you lost a fight. Upload your gameplay clip, and our AI will analyze your positioning, crosshair placement, ability usage, and decision-making to give you concrete advice on how to improve.

It's like having a professional esports coach available 24/7.

## How it Works

1.  **Upload:** Drop a short gameplay clip (10-30 seconds) into the web interface.
2.  **Analyze:** Our AI model, "CoachNet-1", processes the video frame by frame. It identifies key events, your position relative to cover and enemies, and your aiming patterns.
3.  **Review:** The AI generates a "Coaching Card" with specific, timestamped feedback. For example:
    *   `0:07 - Bad Peek: You wide-swung into two angles. Try to 'slice the pie' and clear one angle at a time.`
    *   `0:12 - Crosshair Placement: Your crosshair was aimed at the floor. Keep it at head level to reduce reaction time.`
    *   `0:16 - Wasted Utility: You used your smoke after the enemy already saw you. Use it pre-emptively to block sightlines.`

## Tech Stack

-   **Frontend:** Plain HTML, Tailwind CSS for styling, and vanilla JavaScript for interactivity. No frameworks, just fast, clean code.
-   **Backend (Simulated):** The "AI analysis" is simulated on the client-side for this demo. In a full-scale application, this would involve:
    -   `ffmpeg` for video processing and frame extraction.
    -   A custom Computer Vision model (e.g., YOLO or a fine-tuned ResNet) to detect players, UI elements, and map geometry.
    -   An LLM to generate the human-readable coaching feedback based on the vision model's output.
-   **Deployment:** Deployed automatically via a custom script.
