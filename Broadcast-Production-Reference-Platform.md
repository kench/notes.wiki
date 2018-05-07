**Note:** This is a work in progress!

# Rationale

Bring professional-quality hardware at a relatively reasonable price.  Use dedicated hardware for keying.  Hardware-based keying is more reliable (aka, doesn't crash) and is used in professional broadcast setups.

# Tenets

The broadcast production reference platform (BPRP) is a portable development and reference hardware rack designed for live broadcast.  In addition to serving as a reference platform for exacore (keyer/graphics/etc) development, it is designed to deliver a cost-effective, self-contained, and professional quality live broadcast solution for broadcasters who are using alternative solutions (OBS Studio, Xsplit, Wirecast, Gameshow, etc.)

* The core BPRP is capable of handling HD video (1080p@60FPS) 
* The other BPRP builds can handle 4K video (2160p@30FPS or 2160p@60FPS)
* All BPRPs are capable of low-latency monitoring of sources - this is important for video games
* Graphics rendering is done on a separate computer connected to the switcher's linear keyer using two SDI cables (key and fill)

Bring your own streaming PC and capture card (recommendation coming soon).

# Parts List

## HD Graphics Computer

* PC with free PCIe x4 slot
* SDI Output Card: [DeckLink Duo 2](https://www.blackmagicdesign.com/products/decklink/techspecs/W-DLK-31)

## BPRP Core

_The bare essentials.  Relatively cheap.  No 4K recording.  Bring your own computer and monitors._

* **Rack:** [SKB 1SKB-R6W 6U Roto Rolling Rack](https://www.bhphotovideo.com/c/product/684676-REG/SKB_1SKB_R6W_1SKB_R6W_6U_Roto_Rolling.html)
* **Video Switcher:** [ATEM Television Studio HD 4K](https://www.blackmagicdesign.com/products/atemtelevisionstudio/techspecs/W-APS-11)
* **Recorder:** [HyperDeck Studio Mini](https://www.blackmagicdesign.com/products/hyperdeckstudiomini/techspecs)


## BPRP Basic

_The bare essentials, but in 4K.  Bring your own computer and monitors._

* **Rack:** [SKB 1SKB-R6W 6U Roto Rolling Rack](https://www.bhphotovideo.com/c/product/684676-REG/SKB_1SKB_R6W_1SKB_R6W_6U_Roto_Rolling.html)
* **Video Switcher:** [ATEM Television Studio HD 4K](https://www.blackmagicdesign.com/products/atemtelevisionstudio/techspecs/W-APS-11)
* **Recorder:** [HyperDeck Studio Pro](https://www.blackmagicdesign.com/products/hyperdeckstudio/techspecs/W-HYD-03)
* **SDI Router:** [Smart Videohub CleanSwitch 12x12](https://www.blackmagicdesign.com/products/smartvideohub/techspecs/W-VHS-05)


## BPRP Deluxe

**Incomplete!**

_Everything (and the kitchen sink). Do not build this at home._

* **Rack:** [SKB 1SKB-R8W 8U Roto Rolling Rack](https://www.bhphotovideo.com/c/product/684684-REG/SKB_1SKB_R8W_1SKB_R8W_8U_Roto_Rolling.html)
    * **Rationale:** 8U is large enough to contain all of the equipment needed and ship via ground transportation affordably

(Things I would like to add: Wireless microphone system, compressor, 4K monitor, Gigabit ethernet switch with 10GbE uplinks, rack-mount PC)