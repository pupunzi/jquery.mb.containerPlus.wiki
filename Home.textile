h1. jquery.mb.containerPlus 2.5.0

!http://dl.dropbox.com/u/1976976/gitHub//mb.containerPlus.png(mb.containerPlus)!

This is a jQuery component to build a window interface for your webpages.

h3. go to "Demo page":http://www.open-lab.com/mb.ideas/index.html#mbContainerPlus
go to "blog page":http://pupunzi.open-lab.com/mb-jquery-components/mb-containerplus/

h2. Dependencies:

  * ui.core.js
  * ui.draggable.js
  * ui.resizable.js
  * *optional*: jquery.metadata.js

h2. JS call: 

<pre><code>
      $(".containerPlus").buildContainers({
        containment:"document",
        elementsPath:"elements/",
        onCreate:function(o){},
        onResize:function(o){},
        onClose:function(o){},
        onCollapse:function(o){},
        onIconize:function(o){},
        onDrag:function(o){},
        onRestore:function(o){},
      });
</code></pre>

h2. HTML constructor:

<pre><code>
  <div class="containerPlus draggable resizable {buttons:'m,c,i', icon:'browser.png', skin:'white', width:'500',iconized:'true', dock:'dock', grid:100, rememberMe:true, title:'My container title'}" style="top:100px;left:400px">
          [your contenet]
  </div>
</code></pre>

h2. Parameters:

Those are the general attribute for all the containers you are initializing with a single call:
  * <b>containment</b>:"document", (string) <i>the container containment once dragged;</i> can be any jQuery DOM Element
  * <b>elementsPath</b>:"elements/", (string) <i>the path where the container looks for icons</i>
  * <b>collapseEffect</b>:"slide", (string) <i>"slide" or "fade" the effect to use while minimizing</i>
  * <b>mantainOnWindow</b>:true (boolean) <i>define if the container should stay inside the screen view</i>
  * <b>effectDuration</b>:300 (int) <i>time in milliseconds for the effect</i>
  * <b>zIndexContext</b>:'auto' (string) <i>'auto' means the container will have the highest z-index once active; you can pass also a CLASS attribute to set wich element should be affected by the bringToFfront function</i>

<b>Callbacks:</b>

  * <b>onCreate</b>:function(){}, (function) <i>fired once the container is initialized</i>
  * <b>onCollapse</b>:function(){}, (function) <i>fired on container collapse event</i>
  * <b>onBeforeIconize</b>:function(){}, (function) <i>fired just before the container iconize event</i>
  * <b>onIconize</b>:function(){}, (function) <i>fired on container iconize event</i>
  * <b>onClose</b>: function(){}, (function) <i>fired on container close event</i>
  * <b>onResize</b>: function(){}, (function) <i>fired on container resize event</i>
  * <b>onDrag</b>: function(){}, (function) <i>fired on container drag event</i>
  * <b>onRestore</b>:function(){}, (function) <i>fired on container restore event</i>

  <i>each of the above functions accepts event and object ( function (e,o){} )</i>

To add custom behaviours to each container either you can set params as attributes to the DIV tag or (using jQuery.metadata.js) add params in the class attribute as JSON:

<pre><code>
<div class="containerPlus draggable resizable" buttons='m,c,i'  icon='browser.png'  skin='white' width='500' iconized='true'  dock='dock'  grid=100 style="top:100px;left:400px">
</code></pre>

or

<pre><code>
<div class="containerPlus draggable resizable {buttons:'m,c,i', icon:'browser.png', skin:'white', width:'500',iconized:'true', dock:'dock', grid:100}" style="top:100px;left:400px">
</code></pre>

<b>to set it draggable:</b> add "draggable" as className.<br>
<b>to set it resizable:</b> add "resizable" as className.<br>

  * <b>content</b>:the url of the content to be call via Ajax once the container is initialized;
  * <b>buttons</b>:"m"= minimize "c"= close "i"= iconize. Add 1 or more comma separated;
  * <b>icon</b>: the name of the top-left icon of the container;
  * <b>skin</b>: the name of the skin declared in the CSS file of the container;
  * <b>iconized</b>: "true" or "false". define if the container start as iconized or not;
  * <b>collapsed</b>:"true" or "false". define if the container start as collapsed or not;
  * <b>width</b>: the width of the container;
  * <b>height</b>: the height of the container;
  * <b>dock</b>: the ID of the docking element in the page;
  * <b>grid</b>: a number rapresenting the x and y grid if draggable;
  * <b>gridx</b>: a number rapresenting the x grid if draggable;
  * <b>gridy</b>: a number rapresenting the y grid if draggable;
  * <b>rememberMe</b>: a boolean. this param tells the component either to set cookies for this container or not;
  * <b>title</b>: the title of the container;

h2. methods:

<b>jQuery.fn.mb_fullscreen()</b><br>
Bring the container to fullscreen mode

<b>jQuery.fn.mb_getState(attr)</b><br>
Return the actual state of the container as boolean<br>
States:
  * closed
  * collapsed
  * iconized

<b>jQuery.fn.mb_changeContainerContent(url, data)</b><br>
To change the content of the container via Ajax on the fly<br>
  * url: the path of the ajax page.
  * data: the params to pass on the request.

<b>jQuery.fn.mb_bringToFront() </b><br>
To get the higher z-index for the container.

<b>jQuery.fn.mb_toggle()</b><br>
To switch between restore and collapse state.

<b> jQuery.fn.mb_close()</b><br>
To close the container.

<b> jQuery.fn.mb_open()</b><br>
To open the container.

<b> jQuery.fn.mb_iconize()</b><br>
To switch between iconize and restore state.

<b> jQuery.fn.mb_resizeTo(w,h)</b><br>
To change the dimension of the container.
  * w: the width of the container.
  * h: the height of the container.

<b> jQuery.fn.mb_centerOnWindow(anim)</b><br>
To center the container on the window.
  * anim: boolean if you want to animate the event or not.

<b> jQuery.fn.mb_switchFixedPosition()</b><br>
To toggle the position of the container from "absolute" to "fixed".

<b> jQuery.fn.mb_switchAlwaisOnTop()</b><br>
To toggle the z-index of the container from an always on top order index and it's original z-index.