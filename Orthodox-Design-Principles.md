## 0. Prioritize _text first_  
Text is always legible, always primary. Visuals are optional.

---

## 1. Preserve the _input rhythm_  
Prefer synchronous ops for fast transitions, even with I/O — don’t break the rhythm.  
Let layout evolve, but never hijack ongoing input.  
If an input disappears, leave a void or disable it — don’t replace it with something else.  
Change input semantics only through explicit user interaction.  
Avoid rebinding keys or stealing gestures.  
Maintain selection across re-sorting and filtering.  
If layout must re-arrange, block the screen — use splash, loader, or disable the input.  
Repeat UI patterns across screens — consistency beats surprise.  

<details>
<summary>More on input rhythm</summary>

Users often memorize sequences like:  
_Menu → Down → Down → Enter_

If every step is snappy, they’ll execute it blind, without waiting.  
So don’t insert async delays into such flows — keep the UI thread blocked until transitions complete.  
Animations can run on another thread — don’t block them, but don’t advance logic until UI is stable.

</details>

---

## 2. Enable _skill expression_  
Every user is a potential power user. UI must scale from novice to expert.  
Support hotkeys, mnemonics, automation paths.  
Let users skip the mouse entirely if they want but also allow finger taps. Learning curves must start low — but rise.

<details>
<summary>Why it matters</summary>

No ninja was born such.  
Let the user grow — don't force baby steps forever.

</details>

---

## 3. Embrace _history_  
Bring back the best: persistent toolbars, hotkeys, macros.  
Respect muscle memory. Don’t fix what wasn’t broken.

---

## 4. _State clarity_  
Expose all critical state.  
No hidden progress. No silent failure.  
Let the user _see_ and _feel_ what’s going on.

---