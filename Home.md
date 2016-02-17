<section>
<article>
<h1>OpenSim Login Screen <span class="pull-right">Help</span></h1>
Welcome to the OpenSim Login Screen wiki!
</article>

<article>
    <h2>Features</h2>
    Display Logo<br />
    Display Region list<br />
    Display Grid Status<br />
    Display Total users, total regions, visitors, user online, objects prims assets<br />

    <h3>Inworld:</h3>
    <a class="btn btn-default btn-success btn-xs" href="inc/search-inworld.php" target="_blank">
    <i class="glyphicon glyphicon-eye-open"></i> Demo</a>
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
