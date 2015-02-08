# Welcome to the IGLO wiki!

## Development notes
* Debug message:
> (gimp-message (string-append "img_idx: "(number->string (- (/ img_nb duplicate) 1))))
* Console call:
> (script-fu-images-grid-layout 1 0 0 0 0 0 0 1 300 1 0 0 TRUE TRUE FALSE 1 TRUE TRUE '(255 255 255) '(255 255 255))
* Console output:
> (print (string-append "Paper width: " (number->string paperWidth)))