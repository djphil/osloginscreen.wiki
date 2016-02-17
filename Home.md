Welcome to the osloginscreen wiki!

<section>
<article>
<h1><?php echo $ossearch; ?> <span class="pull-right">Help</span></h1>
Coming soon ...
</article>

<article>
    <h2>Features</h2>
    SQLite 3 and Mysql compatible<br />
    Create illimited events<br />
    Outworld Search Engine<br />
    Inworld Search Engine<br />
    More coming ...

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
    ; For ossearch custom search engine
    search = "${Const|BaseURL}/ossearch/inc/search-inworld.php"
    </pre>
    <h3>OpenSim.ini</h3>
    <pre>
    [DataSnapshot]
    index_sims = true
    data_exposure = all
    gridname = "OwiGrid"
    default_snapshot_period = 3600
    snapshot_cache_directory = "DataSnapshot"
    data_services = "${Const|BaseURL}/inc/register.php"

    [Search]
    Module = "OpenSimSearch";
    SearchURL = "${Const|BaseURL}/ossearch/inc/query.php"
    </pre>
</article>

<article id="AddEvent">
    <h2>Add Event</h2>
    Only the region/parcel owner is authorised to add a event to the OpenSim Search.
    <ol>
        <li>...</li>
        <li>...</li>
        <li>...</li>
    </ol>
</article>

<article id="RemoveEvent">
    <h2>Remove Event</h2>
    Only the region/parcel owner is authorised to remove a event from the OpenSim Search.
    <ol>
        <li>...</li>
        <li>...</li>
        <li>...</li>
    </ol>
</article>

<article>
    <h2>License</h2>
    GNU/GPL General Public License v3.0<br />
</article>

<article>
    <h2>Credit</h2>
    Philippe Lemaire (djphil)
</article>

<article>
    <h2>Donation</h2>
    <?php include_once("inc/paypal.php"); ?>
</article>

</section>
