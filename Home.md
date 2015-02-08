# Welcome to the IGLO wiki!

## Development notes
- Call script from console:
  - `(script-fu-images-grid-layout 1 0 0 0 0 0 0 1 300 1 0 0 TRUE TRUE FALSE 1 TRUE TRUE '(255 255 255) '(255 255 255))`
- Debug message box in script code:
  - `(gimp-message (string-append "img_idx: "(number->string (- (/ img_nb duplicate) 1))))`
- Text output to the console:
  - `(print (string-append "Paper width: " (number->string paperWidth)))`