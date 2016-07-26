# Vim cheatsheet

## Commands

	.   # repeat last command/block of commands (eg insertion of text)
	~   # toggle case
	gU  # make uppercase
	i   # insert before cursor (use open bracket/quote as motions to select enclosed region for editing)
	I   # insert at start of line
	A   # insert at end of line
	O   # insert on previous line
	o   # insert on next line
	w   # start of next word (excludes)
	b   # start of previous word
	e   # end of current word (includes)
	f)  # jump to next occurance of ')', use ',' ';' to go to prev/next one
	F   # jump to previous occurance of ...
	t)  # jump to before next occurance of ')' on the same line 
	T   # jump to before previous occurance of ...
	cw  # delete to the end of current word and start inserting in its place (any movement command can be substituted for w)
	cc  # delete line and start inserting
	C   # delete from cursor to end of line and start inserting
	dt) # delete till ')' (excluding), same for t
	df) # delete till ')' (including), same for t
	S   # substitute line, as above
	x   # delete character under cursor
	X   # delete character before cursor
	d   # delete motion (use open bracket/quote as motions to select enclosed region for editing)
	dd  # delete/cut line
	D   # delete to end of line (leaves newline)
	y   # yank/copy
	yy  # yank/copy line
	Y   # yank/copy to end of line (excludes newline) ????
	p   # paste after cursor
	P   # paste before cursor
	xp  # transpose char
	0   # start of line
	^   # first non blank char
	$   # end of line
	=   # indent
	<   # shift left
	>>  # indent line, prepend with operator
	<<  # unindent line
	^T  # indent in visual
	^D  # unindent in visual
	==  # autoindent line
	v   # visual select
	V   # visual select whole line
	^V  # visual block (column editing) use I to insert before in block mode
	gv  # reselect lines
	gg  # first line
	G   # last line
	H   # screen top
	L   # screen bottom
	^G  # show line and col number
	5G  # 5th line
	/   # search forward, n for next, N for previous
	?   # search backwards
	*   # searches word under cursor
	#   # searches backwards for word under cursor
	%   # select matching bracket, or jump to nearest if enclosed
	u   # undo
	U   # redo
	^R  # redo (undo the undo)
	:!  # execute external commands

	:s/foo/bar/g       # Change each 'foo' to 'bar' in the current line.
	:%s/foo/bar/g      # Change each 'foo' to 'bar' in all the lines.
	:s/foo/bar/gic     # per line, all occurances, case insenstive, ask for confirmation
	:%s/foo/bar/gI     # whole doc, case sensitive
	:%s/\<foo\>/bar/gc # Change only whole words exactly matching 'foo' to 'bar'; ask for confirmation.
	:5,12s/foo/bar/g   # Change each 'foo' to 'bar' for all lines from line 5 to line 12 (inclusive).
	:ls      # list open files
	:bn      # next file in buffer
	:bp      # prev file in buffer
	:bd      # delete file from buffer
	:enew    # create new file or :new ?
	:sp      # split window hori, add file name after to open as well
	:vs      # split window vert
	^w hjkl/arrows # move curosr to window l/d/u/r
	^w ^w    # move cursor to next window
	^w t     # move cursor to top left window
	^w HJKL  # move current window to l/d/u/r and make full width
	^w r     # rotate windows CW
	^w +-<>  # adjust window height/width, prepend with motion
	^w vS    # split left-right/up-down
	^w _=    # maximise/make windows equal size
	^w q     # closes split
	^o       # jump back
	^i       # jump forward
	:r       # read external output into current file
	:e       # open for editing
	:w       # save file (add filename to save as)
	:wa      # save file all open files
	:wq      # save and quit
	:xa      # save all and quit
	:qa!     # force quit all
	ZZ       # write and quit
	ZQ       # quit without saving

## Etc
[Enable the use of numpad via PuTTY](http://vim.wikia.com/wiki/PuTTY_numeric_keypad_mappings)
`Terminal>Features>Disable application keypad mode`