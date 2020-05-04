<h1>OpenSim Login Screen v0.3</h1>

Welcome to the OpenSim Login Screen wiki!

<h2>Demo</h2>

![OpenSim Login Screen v0.3](https://github.com/djphil/osloginscreen/blob/master/img/screenshots/screenshot_01.png?raw=true)

<h2>Features</h2>

* Display Logo
* Display Region list
* Display Grid Status
* Display Total users
* Display Total regions (Single and Var)
* Display Total visitors (24h and 30 Days)
* Display Total user online (Local and Hypergrid)
* Display Total objects
* Display Total prims
* Display Total assets
* Responsive
* Dynamic Css
* Transparency
* Fade In
* Matrix
* and more ...

<h2>Requierment</h2>

Mysql, Php5, Apache<br />
OpenSimulator v0.9.x

<h2>Download</h2>

<a class="btn btn-default btn-success btn-xs" href="https://github.com/djphil/osloginscreen">
<i class="glyphicon glyphicon-save"></i> GitHub</a> Source Code

<h2>Install</h2>

* Edit the config.php file and configure it

<h3>Robust.ini</h3>

<pre>
    [GridInfoService]
    ; login page: optional: if it exists it will be used to tell the client to use
    ; this as splash page
    ; welcome = ${Const|BaseURL}/welcome
	welcome = "${Const|BaseURL}/osloginscreen"
</pre>

<h2>License</h2>

GNU/GPL General Public License v3.0

<h2>Credit</h2>

Philippe Lemaire (djphil)