For our course project only 6 DC geared motors are required.


T= μ x M x g x D/2 η Here,

μ= Coefficient of Friction

T= Load Torque in N-m (convert it into kg-cm)

D= Diameter of the pulley in m

g= acceleration due to gravity

η= Drive efficiency(assuming it as 0.9)

P= 2 x π x N x T/60 Here,

P= Power in watts/min

N= Revolutions per minute(speed)

T= Load Torque in kg-cm


<html>
<body>
<!--StartFragment-->

Rated RPM at 12V | Rated Torque in Kg-cm at 12V
-- | --
1000 | 0.12
500 | 0.25
300 | 0.35
200 | 0.5
150 | 0.8
100 | 1.2
60 | 2
30 | 4
15 | 8
10 | 12
3.5 | 30

<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">We will use the motor of 60rpm<span> </span></p><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

Sl.no | Components | Quantities | Operating voltage | Operating current of each component | Total current
-- | -- | -- | -- | -- | --
01 | DC geared motors | 4 | 12V | 300mA | 300×4= 1200mA
02 | Arduino mega 2560 | 1 | 5V | 100mA | 100×1=100mA
03 | Motor driver module | 2 | 5V | 4A | 4×2=8000mA
04 | LCD display | 1 | 10V | 1mA | 1×1=1mA
05 | Bluetooth HC Model | 2 | 5v | 40mA | 40x2=80mA
06 | LED lighting | 1 | 3.6v | 30mA | 30x1=30mA

<!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment-->

2V | 5V
-- | --
1201mA = 1.2A | 8490mA = 8.49A

<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">So we can use 5 A adapter for 12V power supply and 10A adapter for 5V power supply.</p><h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a id="user-content-battery" class="anchor" aria-hidden="true" href="https://github.com/R-division-2021-2022-odd/Repo-16/wiki/6.Motor-sizing-and-battery-sizing#battery" style="box-sizing: border-box; background-color: transparent; color: var(--color-accent-fg); text-decoration: none; float: left; padding-right: 4px; margin-left: -20px; line-height: 1;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Battery</h2><!--EndFragment-->
</body>
</html>