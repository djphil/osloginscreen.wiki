<section>
<article>
<h1>OpenSim Login Screen v0.1 by djphil (CC-BY-NC-SA 4.0)</h1>
Welcome to the OpenSim Login Screen wiki!
</article>

<article>
    <h2>Features</h2>
    * Display Logo<br />
    * Display Region list<br />
    * Display Grid Status<br />
    * Display Total users<br />
    * Display Total regions<br />
    * Display Total visitors (24h and 30 Days)<br />
    * Display Total user online<br />
    * Display Total objects<br />
    * Display Total prims<br />
    * Display Total assets<br />
</article>

<article>
    <h2>Requierment</h2>
    Mysql or Sqlite 3, Php5 with curl actived, Apache<br />
    Ossl enable with Thread Level to VeryHigh
</article>

<article>
    <h2>Download</h2>
    <a class="btn btn-default btn-success btn-xs" href="https://github.com/djphil/osguide" target="_blank">
    <i class="glyphicon glyphicon-save"></i> GithHub</a> Source Code
</article>

<article>
    <h2>Install</h2>
    <h3>Robust.ini</h3>
    <pre>
    [GridInfoService]
    ; login page: optional: if it exists it will be used to tell the client to use
    ; this as splash page
    ; welcome = ${Const|BaseURL}/welcome
	welcome = "${Const|BaseURL}/osloginscreen"
    </pre>
</article>

<article>
    <h2>License</h2>
    GNU/GPL General Public License v3.0<br />
</article>

<article>
    <h2>Credit</h2>
    Philippe Lemaire (djphil)
</article>
</section>