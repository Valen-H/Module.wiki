rel() -> reload vars.  
Experimental: win(command \<String>) -> save current page state & custom commands (globals: dat = page data,Win = command(s))..  
Experimental: HTMLElement.act([mode|"#$%" \<String>]) -> translate pseudocode : $$code$$ -> dynamically updated node - innerHTML = result of code - 'e' current element - strings must use single-quotes,%%code%% -> replaced with code's value,##code## -> single-run code - no returns,&&CSS$$ auto vendor-prefixes - e.x.:&&&filter:invert(90%);&transform:rotate(45deg);&&-- arguement is the owner-element of the pseudocode -- put pseudo-code inside HTML comments if you face any problems with translation....  
Experimental: ele([cssQuery \<String>, parent \<HTMLElement>, condition \<String>, stopPropagation \<Boolean>]) object -> css query to a node e.x.: ele("#id.class tag[1],body*"), condition's @ is replaced to iteration object..  
Experimental: Deprecated: Array.mas(command \<String>, condition \<String>) array -> run command for each element of the array - element will take the place of "@" symbol(s) in command (you can append escape sequences to it to prohibit translation) e.x.: mas("clr(@,500)",ele("**"))..  
Array.cmp[([depth \<Number>, reversed \<Number>])] -> converts multi-dimensional array to single-dinensional or opposite with specified depth..  
Experimental: dbg([show/hide \<Boolean>]) -> show/hide debugging button (triggers console) - undefined = toggle..  
Experimental: cor([start/stop \<Boolean>, show/hide \<Boolean>]) -> show/hide cursor coordinates (coordinates are stored inside global "crd",window events inside array coor[touchstart,touchmove,touchend,mousemove])..  
Experimental: HTMLElement.src() -> shows source code of element and allows editing..  
Experimental: HTMLElement.xtr() -> extracts href/src resources from element..  
Experimental: [(NodeList|Array|HTMLElement).]mul([element \<HTMLElement>, ]command \<String>) -> runs a CSS style for all vendors (prefixes) - vendor prefix will take the position of "@" symbol(s) on right-hand of assignment e.x.: transform="rotate(45deg)"..  
Experimental: [(NodeList|Array|HTMLElement).]tog([element \<HTMLElement>, ]cmilliseconds \<Number>, value \<Number>[, callback \<String>]) -> toggle visibility of an element..  
Experimental: [(NodeList|Array|HTMLElement).]exp([element \<HTMLElement>, ]cmilliseconds \<Number>, value \<Number>[, callback \<String>]) -> expand/collapse element..  
Experimental: [(NodeList|Array|HTMLElement).]tra([element \<HTMLElement>, ]cmilliseconds \<Number>, value \<Number>[, callback \<String>]) -> reposition element..  
[Array.]rnd([from \<Number>, to \<Number>, non-rounded \<Boolean>])|Rnd|Array.Rnd -> random number/element,leave arg(s) blank for random HEX..  
swt([append \<String>]) -> refresh specific funcs and append flags on auto switch..  
[Math.]dst(x \<Number>, y \<Number>[, d \<Number>]) -> provide (x,y) to calculate distance with pythagorean,provide (x||y,d) to calculate the missing parameter, (x,y,1) for degrees..  
[Math.]Dst(x1 \<Number>, x2 \<Number>, y1 \<Number>, y2 \<Number>) -> dst between 2 objects..  
[Math.]dst3(x \<Number>, y \<Number>, z \<Number>, d \<Number>) -> 3D dst..  
[Math.]Dst3(x \<Number>, y \<Number>, z \<Number>, X \<Number>, Y \<Number>, Z \<Number>) -> Dst between 2 objects..  
[Math.]col(x \<Number>, y \<Number>, X \<Number>, Y \<Number>, dx \<Number>, dy \<Number>, dX \<Number>, dY \<Number>) -> check if boxes collide..  
[Math.]col(X \<Number>, Y \<Number>, dx \<Number>, dy \<Number>, x \<Number>, y \<Number>, r \<Number>) -> box-circle..  
[Math.]col(x \<Number>, y \<Number>, r \<Number>, X \<Number>, Y \<Number>, R \<Number>) -> circle-circle..  
[Math.]col(x \<Number>, y \<Number>, r \<Number>, X \<Number>, Y \<Number>) -> circle-point..  
[Math.]col(x \<Number>, y \<Number>, r \<Number>, ro \<Number>, s \<Number>, X \<Number>, Y \<Number>, R \<Number>, RO \<Number>, S \<Number>) -> perfect polygon collisions..  
[Math.]col3(x \<Number>, y \<Number>, z \<Number>, r \<Number>, X \<Number>, Y \<Number>, Z \<Number>, R \<Number>) -> 3D spheres..  
Experimental: Deprecated: cn() -> import canvas module and css extension..  
[(Number|String|Function).]rep([count \<Number>, command \<Function>, intial \<Number>]) -> repeat a command..  
[(Math|Number).]deg([degrees \<Number>, radians \<Boolean>]) -> convert degrees \<=> radians..  
Experimental: fon() -> adjust viewport to fullscreen..  
[(Number|Math).]anl([number \<Number>, ]min \<Number>, max \<Number>, Min \<Number>, Max \<Number>) -> number from range [min,max] to range [Min,Max] analogically..  
[(Math|Number).]per([number \<Number>, ]percentance \<Number>[, scale=100 \<Number>]) -> returns percentance of number..  
[(String|NodeList|Array|HTMLElement).]crt([elementType \<String|Array>, parent=document \<HTMLElement|NodeList>]) -> create an html element and append on parent..  
Experimental: ajx(URL \<String>[, onloadFunction \<Function>, method="GET" \<String>, data \<String>, synchronous \<Boolean>, username \<String>, password \<String>]) -> perform an AJAX request..  
(String|Array|Number).wrp(wrap \<String>) -> wrap between..  
[(Function|String|Number).]con([command \<Function>, ]interval \<Number>) -> run a command constantly, like setInterval but ignores first interval cooldown time..  
[(String|NodeList|Array|HTMLElement).]rem([element \<HTMLElement|Array|NodeList|String>]) -> remove html element from its parent..  
Object.((ins|Ins)()|_ins|_Ins) -> inspect object enumerable properties or stringify non circular struct..  
Object.((prp|Prp)(index \<Number>)|_prp) -> grab object property (value|key) by index..  
Object.(keys()|Keys) -> an alternative of Object.keys(object).  
Object.(values()|Values) -> an alternative of Object.values(object).  
Deprecated: String.dup(times \<Number>) -> repeat string pattern. Pollyfill of String.repeat..  
[Boolean.](alt([boolean  \<Boolean>])|Alt) -> alternate boolean value..  
Number.(sig()|Sig)|[Math.]sig(number \<Number>) -> signum (+1/-1/0)..  
(Array|String).rmv(index) -> remove item from array/string..  
(String|Array|Number).wrp(wr) -> wrap between..  
Deprecated: Array.(pure()|Pure) -> grab array value instead of pointer..  
Image.(data()|Data) -> export image as base64..  
Array.(shf()|Shf) -> shuffle..  
Object.(last(index \<Number>)|Last) -> last element..  
Object.(first(index \<Number>)|First) -> first element..  
(Number|Math).lim(min \<Number>, max \<Number>) -> limit number range..  
(Number|Math).Lim(min \<Number>, max \<Number>) -> circular limit..  
(Number|Array).(sum()|Sum) -> sum of range (0,this)..  
(Number|Array).(fac()|Fac) -> factorial of range..  
[Object.](bool([item \<Object>])|Bool) -> boolean representation..  
par(function \<String>, number \<Number>, name \<String>, code \<String>) -> create number with specific number of params... E.x. : par("func",5,"param",function(){alert(param2)}||"alert(param2)") - func=function func(param1,param2,param3,param4,param5,param,param0){alert(param2)}..  
Math.(Max|Min)(numarray \<Array>)|Array.((min|max)()|(Min|Max)) -> max/min num of array..  
Array.fill(value \<Object>[, from \<Number>, to \<Number>]) -> fill polyfill..  
[Boolean.]xor(a \<Boolean>[, b \<Boolean>]) -> a or b but not both..  
Array.add(element \<Object>) -> add element if not already in array..  
Array.has(element \<Object>) -> check if array has element..  
Array.togg(element \<Object>) -> toggle array element..  
Array.flt() -> array elements become unique..  
Array.inh(array \<Array>) -> inherit on real array..  
Matrix(2Darray \<Array>) -> math matrix class, m : array, values : singledimensional m, row : row length , column : column length, trans() : transpose, mult(\<Matrix|Number>) : multiply, add(\<Matrix|Number>) : add..  
D(x \<Number>,y \<Number>,z \<Number>) -> 3D point, t(camera \<Array>), T(distance \<Object>), i()..  
err -> errors.  
X -> page width.  
Y -> page height.  
Xx -> screen width.  
Yy -> screen height.  
Dif -> smallest dimension of screen.  
dif -> smallest dimension of page.  
doc -> document.  
loc -> location.  
csl -> console.  
nav -> navigator.  
Win -> window or last load command.  
dat -> page savedata.  
auto -> mode switch, strict = no getters.  
Auto -> like auto but bitwise.  
AUTO -> Auto's constants.  
nul -> function(){}.  
Sec -> uptime.  
alph -> "abcdefghijklmnopqrtsuvwxyz".  
ALPH -> alph.toUpperCase().  
Alph -> (alph+ALPH+"0123456789").  
online -> online.  
prefix -> ["moz","webkit","o","ms","khtml","ie"].  
mobile -> mobile/pc bool.  
UA -> user agent.  
Rnd -> random HEX color.  
cor -> realtime coordinates of cursor ( of cor() ).  
grb(element) -> grab a canvas element.  
mov(!x,!y) -> move pen to (x,y).  
mov(null,50) -> go 50 pixels down.  
mov(50) -> go 50 pixels right.  
mov(50,50,true) -> go 50 pixels right and 50 down.  
ln(x,!y,!X,!Y) -> draw line from pen position (or (X,Y) if set) to (x,y).  
stl(!color,!(stroke/fill)) -> change paint (leave arguement blank for random color).  
wdt(!width) -> set line width (leave blank for random between 1 and 20).  
txt(text,x,y,!fill/stroke,style,align,baseline,width) -> draw text.  
cur(x1,y1,x2,y2,x,y) -> bezier curve.  
cur (x,y,x1,y1) -> quadratic curve.  
ark(x,x,radius,startAngle,endAngle,!arc/tangentArc,!X,!Y) -> circle.  
ell(x,y,rx,ry) -> ellipsis.  
pol(x,y,r,s,sa,a) -> polygon.  
rct(x,y,dx,dy,!(store/fill/stroke)) -> rectangle (undefined=store,0/false/null/""=stroke,1/true=fill).  
stk(!fill/stroke) -> stroke.  
grd(x,y,dx,dy,"0:white,1:black") -> linear gradient.  
grd(x,y,r,x1,y1,r1,"0:cyan,.4:grey,1:magenda") -> radial gradient.  
img("src");this.draw(x,y,dx,dy) -> draw image.  
ld([a,b,c...]) -> line dashing.  
scr(!x,!y,!iframe) -> resize canvas/iframe.  
scr() -> fullscreen.  
frm(code) -> control a second canvas for simultaneous animations.  
scl(!x,!y) -> scale.  
trn(x,y) -> reposition axis (translate), total translation value is stored inside global "trns".  
rot(r) -> rotate.  
dlt(x,y,dx,dy) -> erase square part of canvas.  
lc(!(lineCap/lineJoin),!((butt/bevel)/(square/mitter)/round)) -> line ending or intercept.  
alp(percent/0-1) -> transparency if drawing.  
cop(type) -> global composite operation.  
eff(type,a,b,c,d) -> add effects.  
drg() -> add translation on drag.  
zom() -> add scaling on pinch.  
sha(x,y,color,blur) -> shadow.  
clp(x,y,r) -> clip circle.  
clp(x,y,dx,dy) -> clip square.  
clp() -> clip path.  
edt(imagedata,command) -> process pixels.  
b/beg() -> begin path.  
c/cls() -> close path.  
s/str() -> save.  
r/rst() -> restore.  
e/exp() -> export/copy canvas.  
d[x,y] -> current pen position.  
can -> canvas.  
pen -> canvas 2d context.  
x -> canvas width.  
y -> canvas height.  
X -> innerWidth.  
Y -> innerHeight.  
Xx -> screen width.  
Yy -> screen height.  
UA -> User Agent.  
mobile -> bool.  
un -> measurement unit [x/Xx,y/Yy].  
dif -> smallest dimension of page.  
Dif -> smallest dimension of screen.  
DIF -> smallest dimension of canvas.  
off -> canvas offset difference [x,y].  
Off -> canvas offset [x,y].  
auto -> true/false defines if stk() and beg() happen automatically.  
.nobreak, nobr, nbr, nobreak  
.fullscreen v  
.fullpage %  
.maxw %  
.maxh %  
.fullw v  
.fullh v  
.center, center  
.flexr, .flexc, .flex, .iflex, .iflexr, .iflexc  
.over  
.under  
.scroll  
.scrollY  
.scrollX  
.noscroll  
.resize  
.resizeX  
.resizeY  
.noresize  
.fixed  
.hidden  
.visible  
.animation, .spinner, canvas, svg  
.italic  
.bold  
.block  
.inline  
.rune, r  
.lsd  
.transparent  
.opaque  
.blurout  
.rounded, .rounded:visited, .rounded:link  
.zoom  
.spinner, .spin  
.sepia  
.grey  
.full  
.fade, .blink  
.zoomer  
.loading