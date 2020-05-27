Welcome to my own jetbot wiki where I would like to provide some tipps!

## Bill of materials

linked suppliers located in Germany and/or Switzerland or at least shipping there

* [NVidia Jetson Nano](https://www.reichelt.com/ch/de/nvidia-jetson-nano-kit-4x-1-4-ghz-4-gb-ram-nvidia-gpu-jetson-nano-kit-p280651.html?CTYPE=0&MWSTFREE=0&PROVID=2788&gclid=CjwKCAjw_LL2BRAkEiwAv2Y3SXOMYgGgYc6hGQ94IkTeO0T45ZQclytucH3a1SDKwUsAnWVKW0uCyhoCO78QAvD_BwE&&r=1)
* [Adafruit ADA2927 motor driver](https://www.distrelec.ch/de/schritt-und-dc-motor-featherwing-adafruit-2927/p/30139099?track=true&no-cache=true)<br>
I have also tried to replace the Adafruit motor driver with another one driver actually using the same main IC components, no success. All the Python code is made for the Adafruit motor driver.
* 2x [Motor (TT form factor) and matching wheels](https://www.aliexpress.com/item/32957783068.html?spm=a2g0o.productlist.0.0.262031f1VyXymc&algo_pvid=afe4bc37-1849-4e2b-a01e-82249de1a3e4&algo_expid=afe4bc37-1849-4e2b-a01e-82249de1a3e4-3&btsid=0ab6f82315905318530293903e3b06&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_)<br>
You can also print your own wheels with a 3D printer.
* [Edimax WLAN-N USB-Stick Nano EW-7811Un](https://www.brack.ch/edimax-wlan-n-usb-stick-nano-ew-7811un-324692?utm_source=google&utm_medium=cpc&utm_campaign=%21cc-pssh%21l-d%21e-g%21t-pla%21k1-it%21z-it_multimedia_channable&utm_term=&adgroup_id=95297775786&ad_type=pla&prod_id=324692&gclid=CjwKCAjw_LL2BRAkEiwAv2Y3SdTM6SGKFKhG4vgVbYxBD2JVMHgMSFacbbXzrMRIMxP2nPe_3cwM2BoCxF8QAvD_BwE&hc_fcv=Xs2XvQKYAtRe9SS9~LgqLjLs09O3Ht--Izzzzzzzz~LgjRFX-2GgWTF-2bzzzzzzzz)<br>
Among the cheapest options, potential wifi issues can be fixed.
* [Goobay 10.0 QC 3.0 Powerbank 10000 mAh](https://www.conrad.ch/de/p/goobay-10-0-qc-3-0-powerbank-zusatzakku-lipo-10000-mah-1672443.html?gclid=CjwKCAjw_LL2BRAkEiwAv2Y3SVUp22YtHIYSBWQ2NuG1bWjOaObSaSFkaytnDX6KRhxxSpmdpAba1hoCNTsQAvD_BwE&utm_source=google-shopping-de&utm_medium=search&utm_campaign=shopping-online-de&utm_content=shopping-ad_cpc&WT.srch=1&ef_id=CjwKCAjw_LL2BRAkEiwAv2Y3SVUp22YtHIYSBWQ2NuG1bWjOaObSaSFkaytnDX6KRhxxSpmdpAba1hoCNTsQAvD_BwE%3AG%3As)
* [Jetson Nano Modul IMX219](https://www.ebay.de/itm/Sensor-IMX219-120-FOV-8-Megapixel-3280-2464-Kameramodul-Fur-Jetson-Nano/392393721559?hash=item5b5c7d06d7:g:DkgAAOSwRrNdXt9s)
* []()
* 8x M2x8 screws for attaching the camera and the Jetson Nano board to the chassis
* 4x M3x25 screws and nuts for attaching the motors to the chassis
* Dupont jumper wires
* Chassis<br>
I printed my own chassis on a 3D printer, but you can also buy suitable chassis.



## Tipps
Detailed instructions on the generic hardware and software setup can be found on the official jetbot github site: https://github.com/NVIDIA-AI-IOT/jetbot





## Troubleshooting
If you are working with the jetbot via its web interface and you always lose the wifi connection, try to turn of the power safe mode of the wifi module in the terminal by the command

`sudo iw dev wlan0 set power_save off`


