### VTDL Library

(Please note, this is "Work in progress", not yet complete!)

[Download latest version](https://github.com/orac81/miniapples/raw/refs/heads/main/vtdl/vtdl-latest.zip)

[Download pre-built executables](https://github.com/orac81/miniapples/raw/refs/heads/main/vtdl/vtdl-exe-latest.zip)


VTDL stands for "Very Tiny Development Layer", and is a simple portable C89/C99 library designed to be efficient with very small target systems.

VTDL can cross compile programs for the Commodore C64, Vic20, C16, Pet, BBC, 
ZX Spectrum, ZX81, Atari 400/800, MSDOS-VGA, and Windows and Linux via SDL2.

For example the included demo game Skattabugs is about 3K, runs on an unexpanded 5K VIC20, 
and yet features Hires colour graphics, sound, smooth animation, and many features.

<img src="https://raw.githubusercontent.com/orac81/miniapples/refs/heads/main/vtdl/old/skattabugz-c64-scr1.png">

The source to VTDL is in the folder "tdl". 
Compiler build scripts are included in the "tdl/sh" folder.

The 6502 targets can be build with the OSCAR64 C compiler, which is good for these small systems. 

For example, install OSCAR64, then from the base work dir type:
  
./tmakall	       # Builds all examples/games (in Linux)
./tmak1 skattabugz     # This builds just skattabugz

There are some simple demos in the folder "demo".
See the end of this document for more details on compiling.

This library tries to give the Compiler the best chance possible to optimise the code. 
To do this, it is included as source within the program, rather than as a traditional "lib" file. 
This approach is called "Whole program compilation", and can speed up access between a program and its library.
Furthermore decisions are taken to maximise optimisation for 8 bit systems, ie use of BYTE, using macros to pre-compute paramaters before use. 
For example the Colour defines: TDL_COL_WHITE etc are the actual targets specific codes, so when used no extra lookups are needed. 
This version is based around 8x8 UDG characters, which is the most efficient for 8 bit platforms. Later versions will extend from that.

Set the target (TDL_C64, TDL_VIC20, TDL_ZX..) from the compile line, ie -D TDL_C64

By default TDL assumes it is included with this command:
  #include "../tdl/tdl.c"
so, you run the compiler from a work folder (called "vtdl") with the other folders (tdl, demo, skattabugz, etc) within that.

Your code should have this near the start:

#ifdef TDL_PATH		/* User sets TDL_PATH */
 #include TDL_PATH
#else
 #include "../tdl/tdl.c"
#endif

You can set the macro define TDL_PATH with a new path for the library.

Here is a simple example program to display the ASCII char set:

```
----------------------------------------------------------------------
/* CHRSET.C  -  Simple VTDL demo, show ASCII char set */

#define TDL_REQ_TEXT  1 	/* Text mode only program */
#define TDL_IO_DIRECT 1		/* Set TDL_IO_CON, TDL_IO_SYS or TDL_IO_DIRECT */

  /* The following code should be added to the start of all TDL programs. */
#ifdef TDL_PATH			/*	User sets TDL_PATH */
 #include TDL_PATH
#else
 #include "../tdl/tdl.c"
#endif

int main ()
{
    BYTE x,y,z;
    UINT pos = 0;
    TDL_Initialise (0,NULL);
    TDL_Ink (TDL_COL_YELLOW);
    TDL_PrintStr ("CHARACTER SET: ");
    pos = TDL_ScreenPos(0,3);
	/* Fill the screen */
    for (y=1; y<TDL_VDUY; y++) {
      for (x=0; x<TDL_VDUX; x++) {
        TDL_ScreenSetXY (x,y, TDL_ASC2CHRV(32+((x+y+y)&63)), TDL_COL_PURPLE);
        pos ++;
      }
    }
    while (TDL_GetKey () == 0);
    TDL_Finish ();
    return 0;
}
----------------------------------------------------------------------
```


Here is a more advanced example, a simple game. 
It demonstrates simple hi-res UDG graphics, player movement, scoring, levels, etc.
This is also in the folder "simple", you can build it with:
  ./tmak1 simple
From the root working directory.

```
----------------------------------------------------------------------
/* SIMPLE.C - A very simple demo game for VTDL.
   By A.Millett. 

Build with: ./tmak1 simple  
*/

#define TDL_IO_DIRECT 1    /* Use TDL routines for print */

  /* The following code should be added to the start of all TDL programs. */
#ifdef TDL_PATH                        /* User sets TDL_PATH */
 #include TDL_PATH
#else
 #include "../tdl/tdl.c"
#endif

/*-----------------------------------------------------------------------
   game_ playing code..
-------------------------------------------------------------------------*/

#if (TDL_UDG_MAX > 0)        /* Are UDGs available? If so, set them up.. */

 BYTE pPix[] = {
  0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,    // Empty
  0xaa,0x55,0xaa,0x55,0xaa,0x55,0xaa,0x55,    // Edge
  0x18,0x18,0xe7,0x3c,0x3c,0x3c,0x24,0x66,    // Player
  0x08,0x22,0x1c,0x5d,0x1c,0x22,0x08,0x00,    // Mine
  0x00,0x36,0x7f,0x77,0x7f,0x36,0x1c,0x08,    // Target
  0};

    /* Game char codes */
  #define CHR_SPC      TDL_CHR_ASC32
  #define CHR_EDGE     TDL_UDG_START + 1
  #define CHR_PLAYER   TDL_UDG_START + 2
  #define CHR_MINE     TDL_UDG_START + 3
  #define CHR_TARGET   TDL_UDG_START + 4
#else         
        /* No UDGs, so use ASCII  */
  #define CHR_SPC      TDL_CHR_ASC32
  #define CHR_EDGE     TDL_ASC2CHR('#')
  #define CHR_PLAYER   TDL_ASC2CHR('*')
  #define CHR_MINE     TDL_ASC2CHR(':')
  #define CHR_TARGET   TDL_ASC2CHR('$')
#endif

  /* Game char colours */
#define COL_EDGE     TDL_COL_CYAN
#define COL_PLAYER   TDL_COL_WHITE
#define COL_MINE     TDL_COL_PURPLE
#define COL_TARGET   TDL_COL_YELLOW

#define NO_TARGETS  4                /* No of obj on start screen */
#define FALL_RATE (level*2+2)        /* # mines falling per move */

BYTE playx,playy;        /* Player pos */
BYTE ntarget;            /* # Targets remaining */
BYTE key=0;              /* User key stroke */
BYTE level;              /* Level */
BYTE gameover=0;
UINT score, hiscore = 0;
  /* Move direction array (keys around key 'S')  (dir bit 01=x,23=y) */
BYTE keydir [] = "QWE\0ASD\0ZXC";

void game_help () 
{
    TDL_ScreenClr ();
    TDL_PrintStr ("\n SIMPLE GAME\n\n");
    TDL_Ink (TDL_COL_YELLOW);
    TDL_PrintStr (
        " COLLECT 3 TARGETS\n\n"
        " KEYS AROUND S\n"
        "  QWEADZXC  MOVE\n"
        "  N = NEW GAME\n"
        "  K = QUIT\n\n"
        " HIT SPACE TO PLAY\n\n"
    );
    TDL_Ink (TDL_COL_CYAN);
    TDL_PrintSI ( "    HIGH:",   hiscore); 
    while (TDL_GetKey () != 32);
}

  /* Find random empty square */
UINT game_randpos ()
{
    UINT r;
    BYTE x,y,z;
    for (z=40; z; z--) {
      // x = rand() % TDL_VDUX;   y = 1+(rand() % (TDL_VDUY-1));
      do { x = 1+(rand() & 127); } while (x >= TDL_VDUX-1);   // avoid division, save 150 bytes!
      do { y = 2+(rand() & 31); } while (y >= TDL_VDUY-1);
      r = TDL_ScreenPos (x,y);
      if (TDL_ScreenGet (r) == CHR_SPC) return r;
    }
    return 0;
}

  /* Display score, free mvs, level */
void score_update ()
{
    UINT pos;
    TDL_GotoXY (1,1);
    TDL_PrintInt (score);
    TDL_PrintSI ((char *) "   LEV:",level);
}

  /* Progress to next level. */
void game_new_level () 
{
    BYTE x,y,z;
    UINT pos;
    level ++;
    TDL_ScreenClr ();    
        /* Put player in center */
    playx = TDL_VDUX/2;
    playy = TDL_VDUY/2;
    TDL_ScreenSetXY (playx, playy, CHR_PLAYER, COL_PLAYER); 
        /* Draw edges */
    for (x=0; x< TDL_VDUX; x++) {
      TDL_ScreenSetXY (x,1, CHR_EDGE, COL_EDGE); 
      TDL_ScreenSetXY (x,TDL_VDUY-1, CHR_EDGE, COL_EDGE); 
    }
    for (y=1; y< TDL_VDUY; y++) {
      TDL_ScreenSetXY (0,y, CHR_EDGE, COL_EDGE); 
      TDL_ScreenSetXY (TDL_VDUX-1,y, CHR_EDGE, COL_EDGE); 
    }
        /* Draw targets */
    ntarget = NO_TARGETS;
    for (z=0; z<NO_TARGETS; z++) {
      pos = game_randpos ();
      if (pos) TDL_ScreenSet (pos, CHR_TARGET, COL_TARGET); 
    }
    score_update ();
}

void game_new ()
{
    level = score = 0;
    gameover = FALSE;
    game_new_level ();
}

void player_move ()
{
    BYTE mvdir,px,py;
    BYTE x,y,z=0;
    UINT pos;
    BYTE ch;
    do {
      TDL_Sleep (20);
      key = TDL_GetKey ();
      key = TDL_TOUPPER (key);
    } while (key == 0);

    if (key == 'N' || key == 'K'){
     gameover = TRUE;
     return ;
    }
        /* Is it a direction key? mvdir:bits01=X,23=Y */
    for (mvdir=0; mvdir<12; mvdir++) {
      if (key == keydir[mvdir]) goto play1;
    }
    return ;
play1:
    TDL_ScreenSetXY (playx, playy, CHR_SPC, TDL_COL_BLACK); 
        /* (px,py) = new player position */
    px = playx + (mvdir & 3)-1;  
    py = playy + (mvdir >> 2)-1;
    ch = TDL_ScreenGetXY  (px,py);        /* What is on new pos? */
    switch (ch) {
      case CHR_SPC:        /* Move to empty square.. */
        playx = px; playy = py;
        break;

      case CHR_MINE:                /* Hit mine, game ends */
        for (z=0; z<14; z++) {
          TDL_ScreenSetXY (px,py, CHR_MINE, COL_MINE);     TDL_Sleep (40);
          TDL_ScreenSetXY (px,py, CHR_PLAYER, COL_PLAYER); TDL_Sleep (40);
        }
        gameover = TRUE;
        return ;

      case CHR_TARGET:            /* Collect target, score points */
        score += level; 
        playx = px; playy = py;
        ntarget --;
        if (ntarget == 1) {        /* Next level..  */
          game_new_level ();
        } 
        score_update ();
        break;

      default:  ;
    }
    TDL_ScreenSetXY (playx, playy, CHR_PLAYER, COL_PLAYER);   /* Draw player in new pos */
                  /* Drop mines.. */
    for (z = FALL_RATE; z; z--) {
      pos = game_randpos ();
      if (pos) TDL_ScreenSet (pos, CHR_MINE, COL_MINE); 
    }
    score_update ();
    return ;
}

int main ()
{
    TDL_Initialise (0,NULL);
    #if (TDL_UDG_MAX > 0)        /* Are UDGs available? If so, set them up.. */
      TDL_UDG_Init (pPix, TDL_UDG_START, sizeof (pPix));
    #endif
    TDL_SoundInit ();
        /* Main game loop */
    do {
      game_help ();        /* Display title screen & help */
      game_new ();         /* Start a new game */
      while (gameover == FALSE) {
        player_move ();
      }
      if (score > hiscore) hiscore = score;
      TDL_Sleep (1000);
    } while (key != 'K');
    TDL_Finish ();
    return 0;
}

----------------------------------------------------------------------
```


========================================================================

### API Library & Macros.


This is the API Library as it currently is. 
Note that some functions maybe implemented as Macros with direct inline code on some platforms.
All Functions/Macros start with the letters TDL_...

(NOTE - CURRENTLY THIS API IS LIABLE TO CHANGE, STILL UNDER CONSTRUCTION!)


   SCREEN DRAWING
   --------------

UINT TDL_ScreenPos (BYTE x, BYTE y) 
  Calc Screen char position from X,Y (0 to max-1) 
  Return screen pos, for use with Screen functions.
  The range of X is 0 to (TDL_VDUX-1) and Y:0..(TDL_VDUY-1)

void TDL_ScreenSet (UINT pos, BYTE char, BYTE col) 
  Poke screen char pos with char & colour

void TDL_ScreenSet2 (UINT pos, BYTE char1, BYTE char2, BYTE col) 
  Poke screen char pos with 2 chars.

void TDL_ScreenSetXY (BYTE x, BYTE y, BYTE char, BYTE col) 
  Poke screen XY char pos with char & colour 
  The range of X is 0 to (TDL_VDUX-1) and Y:0..(TDL_VDUY-1)

void TDL_ScreenSetXY2 (BYTE x, BYTE y, BYTE char1, BYTE char2, BYTE col) 
  Poke screen XY char pos with 2 charaters. 

void TDL_ScreenSetNC (UINT pos, BYTE char) 
  Poke screen pos with char (No colour)

BYTE TDL_ScreenGet (UINT pos) 
  Peek screen pos, ret char.

BYTE TDL_ScreenGetXY (BYTE x, BYTE y) 
  Peek screen XY pos, ret char code.

void TDL_ASC2CHRV (BYTE char)
  Convert Ascii char (32-127) to screen code for functions above.
  This macro may use a lookup table, use TDL_ASC2CHR for constant chars.
  NOTE: Some platforms (ie: ZX81) do not have ASCII order for chars.

void TDL_ASC2CHR (BYTE char)
  Convert constant Ascii char (32-127) to screen code (for switch/case, etc)

void TDL_ScreenClr ()
  Clear the screen. Set colour White.

void TDL_DrawPoint (UINT xpos, UINT ypos, UINT color)
  If Hi-res is available, draw a pixel (0..TDL_VDUHX-1, 0..TDL_VDUHY-1)

  
   PRINTING
   --------

void TDL_PrintChar (BYTE ch)
  Print an ASCII charracter.

void TDL_Ink (BYTE ink)
  Set print ink.

void TDL_GotoXY (BYTE x, BYTE y)
   Set cursor pos (1,1..X,Y)

void TDL_SetLeftMargin (BYTE x)
   Set left margin for printing. (1..X) For text centering.
      
void TDL_PrintStr (char *pStr)	
  Print a null-term string.

void TDL_PrintInt (UINT x)		
  Print an unsigned 16-bit integer. Avoids division/recursion.
  
void TDL_PrintSignedInt (int x)		
  Print a signed 16-bit integer.

void TDL_PrintSI (char *istr, UINT iint)
  Print a string, then an unsigned integer.


   KEYBOARD INPUT
   --------------
   
BYTE TDL_GetKeyDown () 
  Get key held down 

BYTE TDL_GetKey_Shift () 
  Return shift status (0 = none)

BYTE TDL_GetKey () 
  Return a keystroke from input buffer.
  
   TIMER FUNCTIONS
   ---------------

UINT TDL_Clock ()
  Get approx 16-bit clock. Counts (TDL_CLOCKS_PER_SEC) every second.
  
void TDL_Sleep (int tim)  
  Sleep time milliseconds 
  
void TDL_FrameSync ()
  Wait for screen flyback (1/50 second for PAL, 1/60 NTSC).
  
  
   SOUND FUNCTIONS
   ---------------

void TDL_Sound (UINT val, BYTE voice)
  Simple sound tone generator.

TDL_SOUND_FREQ2TONE(FHz)
  Macro converts frequency (in hertz) to tone val to use with TDL_Sound.

void TDL_SoundOff (BYTE voice)
  Turn off voice.

void TDL_SoundInit ()
  Initialise sound system.
  
   OTHER FUNCTIONS
   ---------------

UINT TDL_Rand ()
  Simple random function, returns a 16-bit unsigned integer.

void TDL_UDG_Init (BYTE *pPix, UINT chstart, UINT psize)
    pPix    - a pointer to a BYTE array of 8x8 graphics.
    chstart - what poke-code the char maps to. (often TDL_UDG_START)
    psize   - the size of the array.
    
  Set up the UDG chr set. What happens to the data depends on the platform,
  so a Commodore 64/+4/v20 would copy the ROM char set to RAM, then 
  overlay the UDGs at TDL_UDG_START. A ZX_Spectrum or DOS PC may just
  store the pointer for later use when drawing to the hires screen.
  This process is "transparent" to the users code.


void TDL_ScreenBackground (BYTE screen, BYTE border)
  Set screen and border background colours.

BYTE TDL_ScreenMode (UINT sx, UINT sy, BYTE coldepth, BYTE flags)
  Request a screen resolution, sets nearest available. 
  Actual resolution in TDL_VDU_HIX, TDL_VDU_HIY, TDL_VDU_HICOL 
  are the size in pixels of Screen, and colour depth (bits).
  They can be statically defined, or refer to variables/function calls.
  
UINT TDL_Initialise (UINT mode, BYTE *pData)
  Initialise the library. Call this first.
  mode & pData are for future expansion, set these to NULL.

void TDL_Finish ()
  Tell TDL to prepare to end, tidy up variables, unhook IRQs.

------------------------------------------------------------------------------
  
   MACRO DEFINES
   -------------

These Defines set before inlining the VTDL library. This can be done 
within the Users program, or as a command line define, ie: -D[MACRO]

TDL_PATH
  This can be set with a -D TDL_PATH="PATH" command for the compiler.
  The default location is "../tdl/tdl.c"
  The following code should be added to the start of all TDL programs:

  #ifdef TDL_PATH			/*	User sets TDL_PATH */
    #include TDL_PATH
  #else
    #include "../tdl/tdl.c"
  #endif

TDL_CBM - Set this for CBM computers, then set:
          TDL_C64, TDL_VIC20, TDL_C16, TDL_PET, TDL_PET80
TDL_ZX  - Set for ZX-Spectrum
TDL_DOS - Set for a MSDOS .exe build, using VGA Mode 0x13 graphics (320x200x256)
TDL_DOS_BIOS  - Build a DOS .exe that uses BIOS calls to work. 
TDL_SDL2 - Build an SDL2 binary (unfinished). 

TDL_PRINT_ORG  - Sets print origin for TDL_GotoXY, default 1.
TDL_REQ_HIRES  - Request for Full Hires mode to be made available. (WIP)
TDL_REQ_TEXT   - Request Text mode only (no UDG). For CBM platforms
                 this will allow PETSCII versions to be built.
TDL_REQ_NUDG   - Request more UDG for some platforms (5k Vic20)
                 Can be over-ridden by TDL_REQ_TEXT.				
                 
------------------------------------------------------------------------------

The following defines are set by the library, the user can use them for 
portable code.

TDL_RAM
  Indicate an approx ram size for platform.
  Can also be set before inlining TDL_ lib, to tell lib what RAM option to build.
  ie:for Vic20, set to 16 for 16k RAM build.
  
TDL_COL_BLACK, TDL_COL_WHITE, TDL_COL_PURPLE, TDL_COL_BLUE,
TDL_COL_YELLOW, TDL_COL_RED, TDL_COL_CYAN, TDL_COL_GREEN
  These are the basic colours to use in Ink/Colour parameters.

TDL_UDG_MAX
  Indicates the no of UDG charaters available. 
  If zero, you can use ASCII or PETSCII alternatives. ie:
  #if (TDL_UDG_MAX > 0) /* Define UDGs, then #else ASCII.. */

TDL_UDG_START
  Character code of first UDG character.
  
TDL_HAS_PETSCII 
  Indicates a platform has PETSCII graphics available.

TDL_CHRQ0 .. TDL_CHRQ15
  Quarter char cell values, for some targs (ZX81,PETSCII..)
  TDL_CHRQ1 = Top Left .. TDL_CHRQ8 = Bottom Right
  TDL_CHRQ15 = All set.
  To see if available use:  #ifdef TDL_CHRQ0

TDL_VDUX, TDL_VDUY  
  Indicates the size in characters of a Screen, if statically defined.

TDL_HAS_HIRES
  Indicates a platform has full Hi-res graphics available.

TDL_VDU_HIX, TDL_VDU_HIY, TDL_VDU_HICOL
  Indicates the size in pixels of a Screen, and colour depth (bits).
  Can be statically defined, or refer to variables/function calls.

TDL_VDU_STATIC
  Indicates Screen/VDU parameters are statically defined


/*========================================================================
  COMPILING CODE, AND TOOLS:
==========================================================================*/
Generally the VTDL work folder should have the tdl dir, then your projects in 
folders, ie:
  tdl/tdl.c
  addix/addix.c

------------------------------------------------------------------------------
SDL2 targets:
First install SDL2:   
   sudo apt-get install libsdl2-dev
To build  addix/addix.c:
   tdl/sh/tdlmaksdl.sh addix/addix 
Or to built all examples:
  ./tmakall

------------------------------------------------------------------------------
6502 targets:
Download and install OSCAR64.
To build the simple-game example:
   ./tmak1 simple
or:
  tdl/sh/tdlmakosc.sh simple/simple -O2
or to built all examples:
  ./tmakall

```
#This is part of the Build file for 6502 targets with Oscar64. 
#see: "tdl/sh/tdlmakosc.sh" and "tdl/sh/tdlmakosc2.sh"

#!/bin/sh
# tdlmakosc.sh  - Build TDL app with OSCAR64
#  Syntax  ./tdlmakosc.sh progname [parms]   
#  ie: ./tdlmakosc.sh skattabugz/skattabugz -O2 -g
#  Note   -g add asm source
echo "-----------PROGRAM: $1.c"
echo "Building C64..      ($1.c)"
oscar64 -D TDL_CBM -D TDL_C64=1 -D IS_OSCAR=1 -tm=c64 $2 $3 $4 $5 $6 $7 $8 $1.c -o=$1-c64.prg
echo "Building C64-PETSCII..  "
oscar64 -D TDL_CBM -D TDL_C64=1 -D IS_OSCAR=1 -D TDL_REQ_TEXT=1 -tm=c64 $2 $3 $4 $5 $6 $7 $8 $1.c -o=$1-c64-petscii.prg
echo "Building VIC20.."
oscar64 -D TDL_CBM -D TDL_VIC20=1 -D IS_OSCAR=1 -tm=vic20  $2 $3 $4 $5 $6 $7 $8 $1.c -o=$1-v20.prg
echo "Building VIC20-16K.."
oscar64 -D TDL_CBM -D TDL_VIC20=1 -D TDL_RAM=16 -D IS_OSCAR=1 -tm=vic20+16  $2 $3 $4 $5 $6 $7 $8 $1.c -o=$1-v20-16k.prg
#echo "Building VIC20-PETSCII.."
#oscar64 -D TDL_CBM -D TDL_VIC20=1 -D IS_OSCAR=1 -D TDL_REQ_TEXT=1 -tm=vic20  $2 $3 $4 $5 $6 $7 $8 $1.c -o=$1-v20-petscii.prg
echo "Building C16.."
oscar64 -D TDL_CBM -D TDL_C16=1 -D IS_OSCAR=1 -tm=plus4 $2 $3 $4 $5 $6 $7 $8 $1.c -o=$1-c16.prg
echo "Building PET.."
oscar64 -D TDL_CBM -D TDL_PET=1 -D IS_OSCAR=1 -tm=pet  $2 $3 $4 $5 $6 $7 $8 $1.c -o=$1-pet.prg
# etc..
```

------------------------------------------------------------------------------
Z80 targets:

I used Z88DK to build the Spectrum version, in Windows terminal 
see "z88init.bat" & "z88tdl.bat"

To build, to start run:
  tdl\sh\z88init
then:
  tdl\sh\z88tdl tfreax\tfreax
or to build all:
  tdl\sh\z88makall tdl\sh
  
------------------------------------------------------------------------------
MSDOS

I have used MSVC 1.52, the last DOS compiler from MS. See: 
  archive.org/details/ms-vc152
So if MSVC is at d:\msvc15, To build the simple game:
  tdl\sh\tdlmakdos.bat d:\msvc15 simple\simple
To build all:  
  tdl\sh\tdlmakdosall d:\msvc15

```
rem This is the build file for MSDOS .EXE, using Microsofts MSVC1.52 (tdlmakdos.bat)

echo off
echo tdlmakdos msvc152-path dosprog [dosprog2.c ..] [flags..]
echo   ie: tdlmakdos d:\msvc15 demo\hello

echo .
echo Building DOS_VGA version: %2.exe
%1\bin\cl.exe /D "TDL_DOS" /D "TDL_DOS_VGA" /AM /nologo /Gs /G3 /FPi87 /FR /W3 /Oe /O1 /Ot /Ox /Fe%2.exe /I%1\include %2.c %3 %4 %5 %6 %7 %8 %9  -link /NOI /STACK:5120  %1\lib\oldnames.lib %1\lib\mlibc7.lib 
echo .
echo Building DOS_BIOS version: %2-bios.exe
%1\bin\cl.exe /D "TDL_DOS" /D "TDL_DOS_BIOS" /AM /nologo /Gs /G3 /FPi87 /FR /W3 /Oe /O1 /Ot /Ox /Fe%2-bios.exe /I%1\include %2.c %3 %4 %5 %6 %7 %8 %9  -link /NOI /STACK:5120  %1\lib\oldnames.lib %1\lib\mlibc7.lib 
```

------------------------------------------------------------------------------

The UDG mode for drawing graphics is based around 8x8 characters, supplied as 8 Bytes per character. 
I have supplied a tool "tdl/bmp2c.c" that can convert a mono bmp file to C source to put into your code.

Just design the set in your prefered gfx tool, and save as a mono bmp.
Use any width over 32 pixels, any height, the tool will extract 8x8 chars  top-left to bottom right automatically.

To build this tool for Linux, type: cc bmp2c.c -o bmp2c -Os
------------------------------------------------------------------------------

FURTHER NOTES:

Note that some of these functions may still not yet be implemented for
some platforms. Also some might not yet have the fastest/intended code,
optimisation of some functions to Assembler is ongoing for some platforms.

The API provides functions for drawing characters with either coordinates,
(TDL_ScreenSetXY) or linear 16-bit position (TDL_ScreenSet). The latter
method is generally faster for most platforms, especially CBM.

Note that TDL_ScreenSetXY uses (0,0) as top left origin, whereas 
printing and TDL_GotoXY uses (1,1) as is traditional with print functions.
You can set print origin (0,0) with: #define TDL_PRINT_ORG 0

All Functions/Macros start with the letters "TDL_", also variables that 
start with "TDL__" are reserved for internal library use.

Please see the .c program sources in the folders "demo", "skattabugz" etc, 
for examples on using/calling VTDL.

------------------------------------------------------------------------------
Copyright A.Millett 2011-2026. (github.com/orac81)     
The demos and games released as free/open software under GNU GPL3 license. 
  See: www.gnu.org/licenses/gpl-3.0.html
  
Library code itself licensed under Lesser GPL (LGPL), this permits
users to use the library within thier own code without restriction.
(The same licence GNU Compilers use for thier libraries.)

This program, and its source code, is provided for free "as-is",
no liability for its use or misuse is assumed by the author.
------------------------------------------------------------------------------
