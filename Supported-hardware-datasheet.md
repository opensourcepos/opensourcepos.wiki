A standard OSPOS setup is comprised of a web server, a web browser client, a barcode reader, a cash drawer and a receipt printer.
OSPOS supports the following devices:

| Device  | Related information and documentation |
| ------------- | ------------- |
| Machine runtime | The hardware on which OSPOS runs can be anything that runs php, mysql and a webserver. 
See [our Hardware requirements wiki page)](OSPOS-development-index#requirements) |
| Machine usage | The hardware where OSPOS will be consume an use it, could be any that runs Firefox or any modern web browser; wiki info at [OSPOS Installation requirements](OSPOS-development-index#tech-installation), Works perfectly with Mobiles but a PC/MAC is recommended |
| Barcode scanners | Any barcode scanner will work if it's programmed to hit return after scanning. We recommend a [Datalogic scanner](https://www.amazon.com/gp/search/ref=as_li_qf_sp_sr_tl?ie=UTF8&tag=ospos-20&keywords=datalogic%20quickscan&index=aps&camp=1789&creative=9325&linkCode=ur2&linkId=4278b9783c5aaad9dc17ae38debc6f3e) as they are easy to configure and well supported. Mobile barcode reading is not supported yet. |
| Printers  | Depends entirely of [the browser and OS](Printing). We recommend a [Star TSP 1431IU](https://www.amazon.com/gp/search/ref=as_li_qf_sp_sr_tl?ie=UTF8&tag=ospos-20&keywords=Star%20TSP143&index=aps&camp=1789&creative=9325&linkCode=ur2&linkId=68fb044e8a64e9842477d82710e8fd70) or [Epson TM-88VI](https://amzn.to/38XX2VL). If you consider buying one on Amazon then please use our referral links to give something back! |
| Cash drawers  | Can be handled by some printers. Cash drawers are out of scope due to the system being web based.  |
| Credit Card Reader | Not supported |
| Digital Signature Capture | Not supported yet |
