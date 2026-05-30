! calcolo di (a+3)*b
	_EXIT = 1
.SECT .TEXT
start:
	MOV AX,(a)
	ADD AX,3
	MUL   (b)
	PUSH 0
	PUSH _EXIT
	SYS
.SECT .DATA
a: .WORD 5
b: .WORD 3
.SECT .BSS
