# Module.js
win(string (command)) -> save current page state & custom commands (globals: dat = page data,Win = command(s))
	ele(string (query),parent) object -> css query to a node e.x.: ele("#id.class tag[1],body*")
	mas(string (command),array,condition (command)) array -> run command for each element of the array - element will take the place of "@" symbol(s) (you can append escape sequences to it to prohibit translation) e.x.: mas("clr(@,500)",ele("**"))
	act(element) -> translate pseudocode : $$code$$ -> dynamically updated node - innerHTML = result of code - 'e' current element - strings must use single-quotes,%%code%% -> replaced with code's value,##code## -> single-run code - no returns,&&CSS$$ auto vendor-prefixes - e.x.:&&&filter:invert(90%);&transform:rotate(45deg);&&-- arguement is the owner-element of the pseudocode -- put pseudo-code inside HTML comments if you face any problems with translation...
	dbg(show/hide (boolean)) -> show/hide debugging button (triggers console) - undefined = toggle
	src(element) -> shows source code of element and allows editing
	xtr(element) -> extracts href/src resources from element
	cmp(array) -> converts multi-dimensional array to single-dinensional
	mul(element,command) -> runs a CSS style for all vendors (prefixes) - vendor prefix will take the position of "@" symbol(s) e.x.: @transform:rotate(45deg)
	cor(show/hide (boolean)) -> show/hide cursor coordinates (coordinates are stored inside global "crd",window events inside array coor[touchstart,touchmove,touchend,mousemove])
	tog(element,milliseconds,value,callback (func)) -> togle visibility of an element
	exp(element,milliseconds,array ([width,height]),callback) -> expand/collapse element
	tra(element,milliseconds,array ([X,Y]),callback) -> reposition element
	rnd(from,to) -> random number,leave arg(s) blank for random HEX
	dst(x,y,d) -> provide (x,y) to calculate distance with pythagorean,provide (x||y,d) to calculate the missing parameter, (x,y,1) for degrees
	col(x,y,X,Y,dx,dy,dX,dY) -> check if boxes collide
	col(X,Y,dx,dy,x,y,r) -> box-circle
	col(x,y,r,X,Y,R) -> circle-circle
	col(x,y,r,X,Y) -> circle-point
	cn() -> import canvas module and css extension
	rep(count,command,initial) -> repeat a command
	deg(degrees,radians) -> convert degrees <=> radians
	per(percent,value,scale(100)) -> returns percentance
	crt(elementType,parent) -> create and append element
	ajx(url,function,method,data) -> AJAX request,returned object src property holds URL
	con(command,interval) -> run a command constantly
	rem(elem) -> remove html element
	ins(object) -> inspect object
	dup(string,times) -> repeat string pattern
	alt(boolean) -> alternate boolean value
	sig(number) -> signum (+1/-1/0)
	.rmv(index) -> remove item from array/string
	Array.pure() -> grab array value instead of pointer
	Image.data() -> export image as base64
	Array.shf() -> shuffle
	Number..lim(min,max) -> limit number range
	bool(str) -> string boolean
	par(func,num,nam,cod) -> create number with specific number of params... E.x. : par("func",5,"param",function(){alert(param2)}||"alert(param2)") - func=function func(param1,param2,param3,param4,param5,param,param0){alert(param2)}
# Canvas.js
### Module.js required
grb(element) -> grab a canvas element
	mov(!x,!y) -> move pen to (x,y)
	mov(null,50) -> go 50 pixels down
	mov(50) -> go 50 pixels right
	mov(50,50,true) -> go 50 pixels right and 50 down
	ln(x,!y,!X,!Y) -> draw line from pen position (or (X,Y) if set) to (x,y)
	stl(!color,!(stroke/fill)) -> change paint (leave arguement blank for random color)
	wdt(!width) -> set line width (leave blank for random between 1 and 20)
	txt(text,x,y,!fill/stroke) -> draw text
	cur(x1,y1,x2,y2,x,y) -> bezier curve
	cur (x,y,x1,y1) -> quadratic curve
	ark(x,x,radius,startAngle,endAngle,!arc/tangentArc,!X,!Y) -> circle
	rct(x,y,dx,dy,!(store/fill/stroke)) -> rectangle (undefined=store,0/false/null/""=stroke,1/true=fill)
	stk(!fill/stroke) -> stroke
	grd(x,y,dx,dy,"0:white,1:black") -> linear gradient
	grd(x,y,r,x1,y1,r1,"0:cyan,.4:grey,1:magenda") -> radial gradient
	img("src");this.draw(x,y,dx,dy) -> draw image
	ld([a,b,c...]) -> line dashing
	scr(!x,!y,!iframe) -> resize canvas/iframe
	scr() -> fullscreen
	frm(code) -> control a second canvas for simultaneous animations
	scl(!x,!y) -> scale
	trn(x,y) -> reposition axis (translate), total translation value is stored inside global "trns"
	rot(r) -> rotate
	dlt(x,y,dx,dy) -> erase square part of canvas
	lc(!(lineCap/lineJoin),!((butt/bevel)/(square/mitter)/round)) -> line ending or intercept
	alp(percent/0-1) -> transparency if drawing
	cop(type) -> global composite operation
	eff(type,a,b,c,d) -> add effects
	drg() -> add translation on drag
	zom() -> add scaling on pinch
	sha(x,y,color,blur) -> shadow
	clp(x,y,r) -> clip circle
	clp(x,y,dx,dy) -> clip square
	clp() -> clip path
	edt(imagedata,command) -> process pixels
	b/beg() -> begin path
	c/cls() -> close path
	s/str() -> save
	r/rst() -> restore
	e/exp() -> export/copy canvas
	d[x,y] -> current pen position
	can -> canvas
	pen -> canvas 2d context
	x -> canvas width
	y -> canvas height
	X -> innerWidth
	Y -> innerHeight
	Xx -> screen width
	Yy -> screen height
	UA -> User Agent
	mobile -> bool
	un -> measurement unit [x/Xx,y/Yy]
	dif -> smallest dimension of page
	Dif -> smallest dimension of screen
	auto -> true/false defines if stk() and beg() happen automatically