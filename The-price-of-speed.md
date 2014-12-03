only random notes for now

flight mode on, screen completely idle, Vbbx=0x11
deepest sleep state - 5 (it considerably increases wakeup delay compared to 3)
Load generated with [Stability test](https://play.google.com/store/apps/details?id=com.into.stability)

* 1000MHz @ 1.2875V (APE_MAX_OPP)
  * idle
    * ddr/ape opp 50/50 -> 123mA
    * ddr/ape opp 100/50 -> 135mA
    * ddr/ape opp 100/100 -> 145mA
  * full load
    * ddr/ape opp 50/50 -> 241mA
    * ddr/ape opp 100/50 -> 257mA
    * ddr/ape opp 100/100 -> 272mA
* 900MHz @ 1.2250V (APE_100_OPP)
  * idle
    * ddr/ape opp 50/50 -> 115mA
  * load
    * ddr/ape opp 50/50 -> 212mA
* 800MHz @ 1.1150V (APE_100_OPP)
  * idle
    * ddr/ape opp 50/50 -> 107mA
  * load
    * ddr/ape opp 50/50 -> 189mA
* 600MHz @ 1.0250V (APE_50_OPP)
  * idle
    * ddr/ape opp 50/50 -> 102mA
  * load
    * ddr/ape opp 50/50 -> 149mA (this seems low - from calculation it should be arount 167-170)
* 400MHz @ 0.9375V
  * idle
    * ddr/ape opp 50/50 -> 90mA
  * load
    * ddr/ape opp 50/50 -> 128mA
* 200MHz @ 0.9125V (ARM_EXT_OPP)
  * idle
    * ddr/ape opp 50/50 -> 87mA
  * load
    * ddr/ape opp 50/50 -> 107mA
* 100MHz @ 0.9125V
  * idle
    * ddr/ape opp 50/50 -> 85mA
  * load
    * ddr/ape opp 50/50 -> 95mA
