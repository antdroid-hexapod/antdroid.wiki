<script type="text/javascript">
function prepareList() {
    jQuery('#expList').find('li:has(ul)') 
    .addClass('el_collapsed')
    .children('ul').hide();
    jQuery('#expList').find('.expandIcon')
    .click( function(evt) {
        if (this == evt.target) {
            jQuery(this).toggleClass('el_expanded');
            jQuery(this).children('ul').toggle('medium');
        }
        // Impedir la propagación de eventos
        if (!evt) var evt = window.event;
        evt.cancelBubble = true; // in IE
        if (evt.stopPropagation) evt.stopPropagation(); 
    });
};
 
#expList ul {
    list-style: none;
    margin:0;
    padding:0;
    cursor: pointer;
}
#expList li {
    list-style: none;
    margin:0;
    padding:0;
    cursor: pointer;
    text-indent:0px;
    background-position: 1px 8px;
    padding-left: 20px;
    background-repeat: no-repeat;
}
#expList .el_collapsed {
    background-image: url(/images/collapsed.png);
}
 
#expList .el_expanded {
        background-image: url(/images/expanded.png);
}

jQuery(document).ready( function() {
    prepareList()
});
</script>


<div style="background: #f0ffff">
<h2>Lugares interesantes en Córdoba</h2>
<ul id="expList">
  <li class="expandIcon"><h3>Turismo</h3>
    <ul>
      <li class="expandIcon">Atracciones
        <ul>
          <li>Palacio de Moret</li>
          <li>plaza de toros</li>
          <li>Alcázar de los Reyes Cristianos</li>
          ...
  </li>
</ul>
</div>







<h2>Menu</h2>
<ul id="expList">
    <li>
    	<h3><a href="https://github.com/pando85/antdroid/wiki/Home">Home</a></h3>
    </li>
    <li>
    	<h3><a href="https://github.com/pando85/antdroid/wiki/About">AntDroid</a></h3>
    </li>
    <li>
    	<h3><a href="https://github.com/pando85/antdroid/wiki/Community">Community</a></h3>
    </li>
    <li>
    	<h3><a href="https://github.com/pando85/antdroid/wiki/Assembly-guide">Assembly guide</a></h3>
    	<ul id="expList">
    		<li>Hardware components</li>
    		<li>Assembly</li>
    		<li>Electronical parts</li>
    	</ul>
    </li>
    <li>
    	<h3><a href="https://github.com/pando85/antdroid/wiki/Setup-guide">Setup</a></h3>
    	<ul id="expList">
    		<li>Raspbian OS</li>
    		<li>AntDroid package</li>
    		<li>PS3 controller</li>
    		<li>Raspberry camera</li>
    	</ul>
    </li>
    <li>
    	<h3><a href="https://github.com/pando85/antdroid/wiki/Technical-documentation">Documentation</a></h3>
    </li>
</ul>