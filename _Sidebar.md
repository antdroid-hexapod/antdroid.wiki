#navi {
    list-style-type:none;
}

#navi li{
    margin:2px;
    padding:2px;
    border:1px solid#CCCCCC;
}

#navi li a{
	display:block;
	width:100px;
	padding:4px 0;
	text-decoration:none;
	text-align:left;
	font-size:12px;
	color:#FFFFFF;
	background-color:#000000;
	border-left:10px solid #666666;
}

#navi li a:hover {
	color:#99CC00;
	background-color:#003366;
	border-left-color:#99CC00;
}


<ul id="navi">
    <li>
    	<a href="https://github.com/pando85/antdroid/wiki/Home">Home</a>
    </li>
    <li>
    	<a href="https://github.com/pando85/antdroid/wiki/About">AntDroid</a>
    </li>
    <li>
    	<a href="https://github.com/pando85/antdroid/wiki/Community">Community</a>
    </li>
    <li>
    	<a href="https://github.com/pando85/antdroid/wiki/Assembly-guide">Assembly guide</a>
    	<ul id="expList">
    		<li>Hardware components</li>
    		<li>Assembly</li>
    		<li>Electronical parts</li>
    	</ul>
    </li>
    <li>
    	<a href="https://github.com/pando85/antdroid/wiki/Setup-guide">Setup</a>
    	<ul id="expList">
    		<li>Raspbian OS</li>
    		<li>AntDroid package</li>
    		<li>PS3 controller</li>
    		<li>Raspberry camera</li>
    	</ul>
    </li>
    <li>
    	<a href="https://github.com/pando85/antdroid/wiki/Technical-documentation">Documentation</a>
    </li>
</ul>