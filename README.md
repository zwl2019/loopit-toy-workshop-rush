# TOY WORKSHOP RUSH

Drag the right parts to build each toy on the wishlist and load Santa's sleigh before Christmas morning.

**Topic tag:** 圣诞节

## How to play

- **Drag** a part from the parts tray onto its matching outline on the toy (single finger or mouse). Correct parts snap in with a wooden clack; wrong parts bounce back to the tray.
- The **wishlist card** lists every part the toy needs — tick them off as you build.
- Watch out for **spare parts** in the tray that don't belong to this toy.
- Finish a toy and it gets wrapped in a gift box and loaded onto Santa's sleigh.
- **12 orders in 3 stages:** warm-up toys (3 parts) → bigger builds (5 parts) → timed orders against the clock.
- Clean builds earn **3 stars**; mistakes earn fewer. Keep a **streak** going for bragging rights.
- Run out of time on a timed order and you lose 1 star — then retry that same order, no full restart.
- Load all 12 gifts and watch the sleigh take off, then hit **Play Again**.

Toys to build: Teddy Bear, Toy Train, Rocket, Drum and Plane — each in rotating festive colours.

## Tech notes

- Single self-contained `index.html`: inline CSS/JS, Canvas 2D artwork drawn in code, zero external assets or requests, no SharedArrayBuffer.
- Portrait, mobile-first; layout adapts to 390×844 and 360×800 (and similar) without cropping. DPR capped at 2, particles capped and halved on low-end devices for a smooth 60 fps.
- All sound is synthesized live with WebAudio (part clacks, ribbon wrap, sleigh bells) — no audio files. Sound toggle in the top-right corner.
- Opens straight into the start screen; tap **START BUILDING** to play.
