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
	sig(number) -> signum (+1/-1)
	.rmv(index) -> remove item from array/string
	Array.pure() -> grab array value instead of pointer
	Image.data() -> export image as base64
	Array.shf() -> shuffle
	lim(num,min,max) -> limit number range
	bool(str) -> string boolean