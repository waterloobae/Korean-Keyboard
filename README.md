# Korean-Keyboard
Korean-Keyboard is a browser-based Hangul (한글) input tool designed for users who need to type Korean characters when a native Korean keyboard is unavailable on their device. It implements the full Hangul composition algorithm, automatically combining individual consonants (자음) and vowels (모음) into proper syllable blocks in real time. The keyboard supports both a Korean and an English layout that can be toggled with the 한영전환 button, a Shift key for capital letters and special characters, and a dedicated backspace key that correctly decomposes the last syllable so strokes can be removed one at a time. Typed text appears in a textarea whose font size is adjustable with a slider, and the text can be highlighted and copied to the clipboard.

In addition to text composition, the keyboard integrates direct search shortcuts for Google, Bing, Naver, and Daum, letting you search the typed text immediately in a new browser context. A RESET button clears the textarea and resets all internal state. The keyboard also detects device orientation changes and automatically switches to a landscape-optimised layout (`index-p.html`) when the device is rotated to landscape, and an audible click sound provides tactile-style feedback on every keystroke.

# Live Link
https://waterloobae.github.io/Korean-Keyboard/
