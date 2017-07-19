Here's the boot.sym file for DASMx

    cpu 8080

    code 0x0000	rst0

    code 0x2c	clrscr
    code 0x2f	clrscr_1
    code 0x1a4	display_logo
    code 0x1a9	display_logo_l1
    code 0x1ad	display_logo_l2
    code 0x1bc	display_logo_end

    string 0x121	logo_bitmap 63

    byte 0x7ff6	read_const

    code 0x50	tapein_with_delay
    code 0x53	tapein_delay_l1
    code 0x57	tapein_to_e

    code 0x5d	linger_until_tuned
    code 0x60	wait_for_tune
    code 0x79	tuned_probably

    code 0x8b	measure_period_in_a
    code 0x8f 	mp_wait_flip1
    code 0x9c	mp_wait_flip2

    ; a = сколько бит пропустить до $e6/$19
    code 0xde	sync
    code 0xe6	sync_flip1
    code 0x10a	sync_checkinv
    code 0x114	sync_octet
    code 0x116	sync_nextbit

    byte 0x7FF4	inverse

    code 0x1bf	read_header
    code 0x1c9	e6_ff_detected
    code 0x1df	header_checksum_ok

    code 0x1eb	disp_map_loop
    code 0x1f3	load_loop

    code 0x160	scan_loaded
    code 0x164	scan_loaded_l1
    code 0x16c	scan_loaded_exit

    code 0x41	read_octet

    code 0x16e	load_block
    code 0x181	lb_payload
    code 0x18c	lb_verify_checksum
    code 0x193	lb_checksum_ok
    code 0x194	lb_copy_payload
    code 0x3a	scratch_block_from_map
    code 0x19f	lb_clear

    code 0x1fc	forever

    code 0xa9	tune_in_a
    byte 0x47	__nothing 9

And this is the disassembled listing:


    				;
    				;	Disassembled by:
    				;		DASMx object code disassembler
    				;		(c) Copyright 1996-2003   Conquest Consultants
    				;		Version 1.40 (Oct 18 2003)
    				;
    				;	File:		kristaboot.bin
    				;
    				;	Size:		512 bytes
    				;	Checksum:	DF2F
    				;	CRC-32:		DF5440B0
    				;
    				;	Date:		Wed Jul 19 23:11:05 2017
    				;
    				;	CPU:		Intel 8080 (MCS-80/85 family)
    				;
    				;
    				;
    					org	00000H
    				;
    0000				rst0:
    0000 : 31 F0 7F		"1  "		lxi	sp,07FF0H
    0003 : 3E 30		">0"		mvi	a,030H
    0005 : D3 08		"  "		out	008H
    0007 : 3E 70		">p"		mvi	a,070H
    0009 : D3 08		"  "		out	008H
    000B : 3E B0		"> "		mvi	a,0B0H
    000D : D3 08		"  "		out	008H
    000F : 3E 88		"> "		mvi	a,088H
    0011 : D3 00		"  "		out	000H
    0013 : 3E 80		"> "		mvi	a,080H
    0015 : D3 84		"  "		out	084H
    0017 : AF		" "		xra	a
    0018 : D3 87		"  "		out	087H
    001A : D3 86		"  "		out	086H
    001C : D3 01		"  "		out	001H
    001E : 3E 40		">@"		mvi	a,040H
    0020 : D3 02		"  "		out	002H
    0022 : 3E FF		"> "		mvi	a,0FFH
    0024 : D3 03		"  "		out	003H
    0026 : 3E F0		"> "		mvi	a,0F0H
    0028 : D3 85		"  "		out	085H
    002A : 00		" "		nop
    002B : 00		" "		nop
    002C				clrscr:
    002C : 21 00 00		"!  "		lxi	h,00000H
    002F				clrscr_1:
    002F : 2B		"+"		dcx	h
    0030 : 36 00		"6 "		mvi	m,000H
    0032 : 7C		"|"		mov	a,h
    0033 : B5		" "		ora	l
    0034 : C2 2F 00		" / "		jnz	clrscr_1
    0037 : C3 A4 01		"   "		jmp	display_logo
    				;
    003A				scratch_block_from_map:
    003A : 3E DF		"> "		mvi	a,0DFH
    003C : 93		" "		sub	e
    003D : 6F		"o"		mov	l,a
    003E : 36 00		"6 "		mvi	m,000H
    0040 : C9		" "		ret
    				;
    0041				read_octet:
    0041 : 3E 08		"> "		mvi	a,008H
    0043 : CD DE 00		"   "		call	sync
    0046 : C9		" "		ret
    				;
    0047				__nothing:
    0047 : FF		" "		db	0FFH
    0048 : FF		" "		db	0FFH
    0049 : FF		" "		db	0FFH
    004A : FF		" "		db	0FFH
    004B : FF		" "		db	0FFH
    004C : FF		" "		db	0FFH
    004D : FF		" "		db	0FFH
    004E : FF		" "		db	0FFH
    004F : FF		" "		db	0FFH
    				;
    0050				tapein_with_delay:
    0050 : 3A F6 7F		":  "		lda	read_const
    0053				tapein_delay_l1:
    0053 : 3D		"="		dcr	a
    0054 : C2 53 00		" S "		jnz	tapein_delay_l1
    0057				tapein_to_e:
    0057 : DB 01		"  "		in	001H
    0059 : E6 10		"  "		ani	010H
    005B : 5F		"_"		mov	e,a
    005C : C9		" "		ret
    				;
    005D				linger_until_tuned:
    005D : CD A9 00		"   "		call	tune_in_a
    0060				wait_for_tune:
    0060 : 57		"W"		mov	d,a
    0061 : 0F		" "		rrc
    0062 : 0F		" "		rrc
    0063 : E6 3F		" ?"		ani	03FH
    0065 : 5F		"_"		mov	e,a
    0066 : 82		" "		add	d
    0067 : 67		"g"		mov	h,a
    0068 : 7A		"z"		mov	a,d
    0069 : 93		" "		sub	e
    006A : 6F		"o"		mov	l,a
    006B : CD A9 00		"   "		call	tune_in_a
    006E : BC		" "		cmp	h
    006F : D2 79 00		" y "		jnc	tuned_probably
    0072 : BD		" "		cmp	l
    0073 : DA 79 00		" y "		jc	tuned_probably
    0076 : C3 60 00		" ` "		jmp	wait_for_tune
    				;
    0079				tuned_probably:
    0079 : 82		" "		add	d
    007A : 32 F6 7F		"2  "		sta	read_const
    007D : 3E 08		"> "		mvi	a,008H
    007F : CD DE 00		"   "		call	sync
    0082 : FE 55		" U"		cpi	055H
    0084 : C8		" "		rz
    0085 : FE AA		"  "		cpi	0AAH
    0087 : C8		" "		rz
    0088 : C3 5D 00		" ] "		jmp	linger_until_tuned
    				;
    008B				measure_period_in_a:
    008B : D5		" "		push	d
    008C : CD 50 00		" P "		call	tapein_with_delay
    008F				mp_wait_flip1:
    008F : DB 01		"  "		in	001H
    0091 : E6 10		"  "		ani	010H
    0093 : BB		" "		cmp	e
    0094 : CA 8F 00		"   "		jz	mp_wait_flip1
    0097 : 5F		"_"		mov	e,a
    0098 : D5		" "		push	d
    0099 : D1		" "		pop	d
    009A : 16 00		"  "		mvi	d,000H
    009C				mp_wait_flip2:
    009C : DB 01		"  "		in	001H
    009E : E6 10		"  "		ani	010H
    00A0 : 14		" "		inr	d
    00A1 : BB		" "		cmp	e
    00A2 : CA 9C 00		"   "		jz	mp_wait_flip2
    00A5 : 7A		"z"		mov	a,d
    00A6 : 87		" "		add	a
    00A7 : D1		" "		pop	d
    00A8 : C9		" "		ret
    				;
    00A9				tune_in_a:
    00A9 : E5		" "		push	h
    00AA : D5		" "		push	d
    00AB				L00AB:
    00AB : CD 8B 00		"   "		call	measure_period_in_a
    00AE : 47		"G"		mov	b,a
    00AF : E6 F8		"  "		ani	0F8H
    00B1 : 0F		" "		rrc
    00B2 : 0F		" "		rrc
    00B3 : 4F		"O"		mov	c,a
    00B4 : 0F		" "		rrc
    00B5 : 81		" "		add	c
    00B6 : 4F		"O"		mov	c,a
    00B7 : 21 00 00		"!  "		lxi	h,00000H
    00BA : 16 20		"  "		mvi	d,020H
    00BC				L00BC:
    00BC : CD 8B 00		"   "		call	measure_period_in_a
    00BF : D5		" "		push	d
    00C0 : 16 00		"  "		mvi	d,000H
    00C2 : 5F		"_"		mov	e,a
    00C3 : 19		" "		dad	d
    00C4 : D1		" "		pop	d
    00C5 : B8		" "		cmp	b
    00C6 : DA D8 00		"   "		jc	L00D8
    00C9 : 90		" "		sub	b
    00CA				L00CA:
    00CA : B9		" "		cmp	c
    00CB : D2 AB 00		"   "		jnc	L00AB
    00CE : 15		" "		dcr	d
    00CF : C2 BC 00		"   "		jnz	L00BC
    00D2 : 29		")"		dad	h
    00D3 : 29		")"		dad	h
    00D4 : 7C		"|"		mov	a,h
    00D5 : D1		" "		pop	d
    00D6 : E1		" "		pop	h
    00D7 : C9		" "		ret
    				;
    00D8				L00D8:
    00D8 : 5F		"_"		mov	e,a
    00D9 : 78		"x"		mov	a,b
    00DA : 93		" "		sub	e
    00DB : C3 CA 00		"   "		jmp	L00CA
    				;
    00DE				sync:
    00DE : C5		" "		push	b
    00DF : D5		" "		push	d
    00E0 : 0E 00		"  "		mvi	c,000H
    00E2 : 57		"W"		mov	d,a
    00E3 : CD 57 00		" W "		call	tapein_to_e
    00E6				sync_flip1:
    00E6 : DB 01		"  "		in	001H
    00E8 : E6 10		"  "		ani	010H
    00EA : BB		" "		cmp	e
    00EB : CA E6 00		"   "		jz	sync_flip1
    00EE : 07		" "		rlc
    00EF : 07		" "		rlc
    00F0 : 07		" "		rlc
    00F1 : 07		" "		rlc
    00F2 : 79		"y"		mov	a,c
    00F3 : 17		" "		ral
    00F4 : 4F		"O"		mov	c,a
    00F5 : CD 50 00		" P "		call	tapein_with_delay
    00F8 : 7A		"z"		mov	a,d
    00F9 : B7		" "		ora	a
    00FA : F2 16 01		"   "		jp	sync_nextbit
    00FD : 79		"y"		mov	a,c
    00FE : FE E6		"  "		cpi	0E6H
    0100 : C2 0A 01		"   "		jnz	sync_checkinv
    0103 : AF		" "		xra	a
    0104 : 32 F4 7F		"2  "		sta	inverse
    0107 : C3 14 01		"   "		jmp	sync_octet
    				;
    010A				sync_checkinv:
    010A : FE 19		"  "		cpi	019H
    010C : C2 E6 00		"   "		jnz	sync_flip1
    010F : 3E FF		"> "		mvi	a,0FFH
    0111 : 32 F4 7F		"2  "		sta	inverse
    0114				sync_octet:
    0114 : 16 09		"  "		mvi	d,009H
    0116				sync_nextbit:
    0116 : 15		" "		dcr	d
    0117 : C2 E6 00		"   "		jnz	sync_flip1
    011A : 3A F4 7F		":  "		lda	inverse
    011D : A9		" "		xra	c
    011E : D1		" "		pop	d
    011F : C1		" "		pop	b
    0120 : C9		" "		ret
    				;
    0121				logo_bitmap:
    0121 : 08 2A 1C 7F	" *  "		db	"\x08*\x1C\x7F\x1C*\x08\x00\x00\x00\x00\x00\x00\x00\xEEDHpHD\xEE\xE1@xDDD\xF9\xDC\x89\xC9\xA9\x99\x89\xDC\xE3\x11\x01\x01\x01\x15\xE7\xBB\x11\x1F\x11\x11I\xC7\x80\x00\x00\x00\x00\x00\x80\x08*\x1C\x7F\x1C*\x08"
           1C 2A 08 00	" *  "
           00 00 00 00	"    "
           00 00 EE 44	"   D"
           48 70 48 44	"HpHD"
           EE E1 40 78	"  @x"
           44 44 44 F9	"DDD "
           DC 89 C9 A9	"    "
           99 89 DC E3	"    "
           11 01 01 01	"    "
           15 E7 BB 11	"    "
           1F 11 11 49	"   I"
           C7 80 00 00	"    "
           00 00 00 80	"    "
           08 2A 1C 7F	" *  "
           1C 2A 08		" * "
    				;
    0160				scan_loaded:
    0160 : 21 E1 C1		"!  "		lxi	h,0C1E1H
    0163 : AF		" "		xra	a
    0164				scan_loaded_l1:
    0164 : 2D		"-"		dcr	l
    0165 : CA 6C 01		" l "		jz	scan_loaded_exit
    0168 : B6		" "		ora	m
    0169 : C3 64 01		" d "		jmp	scan_loaded_l1
    				;
    016C				scan_loaded_exit:
    016C : B6		" "		ora	m
    016D : C9		" "		ret
    				;
    016E				load_block:
    016E : 3E FF		"> "		mvi	a,0FFH
    0170 : CD DE 00		"   "		call	sync
    0173 : 67		"g"		mov	h,a
    0174 : CD 41 00		" A "		call	read_octet
    0177 : 6F		"o"		mov	l,a
    0178 : CD 41 00		" A "		call	read_octet
    017B : 4F		"O"		mov	c,a
    017C : 06 7E		" ~"		mvi	b,07EH
    017E : C5		" "		push	b
    017F : 16 00		"  "		mvi	d,000H
    0181				lb_payload:
    0181 : CD 41 00		" A "		call	read_octet
    0184 : 02		" "		stax	b
    0185 : 82		" "		add	d
    0186 : 57		"W"		mov	d,a
    0187 : 0D		" "		dcr	c
    0188 : C2 81 01		"   "		jnz	lb_payload
    018B : C1		" "		pop	b
    018C				lb_verify_checksum:
    018C : CD 41 00		" A "		call	read_octet
    018F : 92		" "		sub	d
    0190 : C2 6E 01		" n "		jnz	load_block
    0193				lb_checksum_ok:
    0193 : 5C		"\"		mov	e,h
    0194				lb_copy_payload:
    0194 : 0A		" "		ldax	b
    0195 : 77		"w"		mov	m,a
    0196 : 23		"#"		inx	h
    0197 : 0D		" "		dcr	c
    0198 : C2 94 01		"   "		jnz	lb_copy_payload
    019B : 7B		"{"		mov	a,e
    019C : E6 80		"  "		ani	080H
    019E : C0		" "		rnz
    019F				lb_clear:
    019F : 26 C1		"& "		mvi	h,0C1H
    01A1 : C3 3A 00		" : "		jmp	scratch_block_from_map
    				;
    01A4				display_logo:
    01A4 : 21 21 01		"!! "		lxi	h,logo_bitmap
    01A7 : 16 C1		"  "		mvi	d,0C1H
    01A9				display_logo_l1:
    01A9 : 1E F0		"  "		mvi	e,0F0H
    01AB : 06 07		"  "		mvi	b,007H
    01AD				display_logo_l2:
    01AD : 7E		"~"		mov	a,m
    01AE : 12		" "		stax	d
    01AF : 23		"#"		inx	h
    01B0 : 1C		" "		inr	e
    01B1 : 05		" "		dcr	b
    01B2 : C2 AD 01		"   "		jnz	display_logo_l2
    01B5 : 14		" "		inr	d
    01B6 : 7A		"z"		mov	a,d
    01B7 : FE CA		"  "		cpi	0CAH
    01B9 : C2 A9 01		"   "		jnz	display_logo_l1
    01BC				display_logo_end:
    01BC : CD 5D 00		" ] "		call	linger_until_tuned
    01BF				read_header:
    01BF : 3E FF		"> "		mvi	a,0FFH
    01C1 : CD DE 00		"   "		call	sync
    01C4 : FE FF		"  "		cpi	0FFH
    01C6 : C2 BF 01		"   "		jnz	read_header
    01C9				e6_ff_detected:
    01C9 : 3E 08		"> "		mvi	a,008H
    01CB : CD DE 00		"   "		call	sync
    01CE : 47		"G"		mov	b,a
    01CF : 3E 08		"> "		mvi	a,008H
    01D1 : CD DE 00		"   "		call	sync
    01D4 : 4F		"O"		mov	c,a
    01D5 : 3E 08		"> "		mvi	a,008H
    01D7 : CD DE 00		"   "		call	sync
    01DA : 90		" "		sub	b
    01DB : 91		" "		sub	c
    01DC : C2 BF 01		"   "		jnz	read_header
    01DF				header_checksum_ok:
    01DF : 26 C1		"& "		mvi	h,0C1H
    01E1 : 3E E0		"> "		mvi	a,0E0H
    01E3 : 90		" "		sub	b
    01E4 : 47		"G"		mov	b,a
    01E5 : 3E E0		"> "		mvi	a,0E0H
    01E7 : 91		" "		sub	c
    01E8 : 4F		"O"		mov	c,a
    01E9 : 69		"i"		mov	l,c
    01EA : 78		"x"		mov	a,b
    01EB				disp_map_loop:
    01EB : 36 FF		"6 "		mvi	m,0FFH
    01ED : 0C		" "		inr	c
    01EE : 69		"i"		mov	l,c
    01EF : B9		" "		cmp	c
    01F0 : C2 EB 01		"   "		jnz	disp_map_loop
    01F3				load_loop:
    01F3 : CD 6E 01		" n "		call	load_block
    01F6 : CD 60 01		" ` "		call	scan_loaded
    01F9 : C2 F3 01		"   "		jnz	load_loop
    01FC				forever:
    01FC : 00		" "		nop
    01FD : C3 FC 01		"   "		jmp	forever

    ;--------------------------------------------------------------
    Symbol table
    ============

    Value		Type	Name
    -----		----	----
    0000		Code	rst0
    002C		Code	clrscr
    002F		Code	clrscr_1
    003A		Code	scratch_block_from_map
    0041		Code	read_octet
    0047		Data	__nothing
    0050		Code	tapein_with_delay
    0053		Code	tapein_delay_l1
    0057		Code	tapein_to_e
    005D		Code	linger_until_tuned
    0060		Code	wait_for_tune
    0079		Code	tuned_probably
    008B		Code	measure_period_in_a
    008F		Code	mp_wait_flip1
    009C		Code	mp_wait_flip2
    00A9		Code	tune_in_a
    00AB		Code	L00AB
    00BC		Code	L00BC
    00CA		Code	L00CA
    00D8		Code	L00D8
    00DE		Code	sync
    00E6		Code	sync_flip1
    010A		Code	sync_checkinv
    0114		Code	sync_octet
    0116		Code	sync_nextbit
    0121		Data	logo_bitmap
    0160		Code	scan_loaded
    0164		Code	scan_loaded_l1
    016C		Code	scan_loaded_exit
    016E		Code	load_block
    0181		Code	lb_payload
    018C		Code	lb_verify_checksum
    0193		Code	lb_checksum_ok
    0194		Code	lb_copy_payload
    019F		Code	lb_clear
    01A4		Code	display_logo
    01A9		Code	display_logo_l1
    01AD		Code	display_logo_l2
    01BC		Code	display_logo_end
    01BF		Code	read_header
    01C9		Code	e6_ff_detected
    01DF		Code	header_checksum_ok
    01EB		Code	disp_map_loop
    01F3		Code	load_loop
    01FC		Code	forever
    7FF4		Data	inverse
    7FF6		Data	read_const

    Number of symbols:			47

    ;--------------------------------------------------------------
