### Revision 1

> Moved from CVS

### Revision 7

> 0.9.1 Release!
> Includes new ee/vu/iop recopmilers.
> 
> zerofrog,

### Revision 8

> Fixed a small bug that executed sse2 code on nonsse2 machines.

### Revision 9

> Bad regression bugs. Fixes taito legends, rez, grandia II.

### Revision 12

> made a copy

### Revision 13

> More fixes for SSE only CPUs

### Revision 14

> More work towards non SSE and non SSE2 support.

### Revision 15

> nonsse builds broke with last change.

### Revision 17

> vc2k5 now compiles thanks to christoph_von_wittich@hotmail.com

### Revision 18

> small SuperVU rec crash
> mmi op for athlon xp CPUs

### Revision 20

> fixes minor crash in supervu

### Revision 22

> mtgs not doesn't crash on gs local-&gt;host transfers for gsdx. (RetainSoftware)

### Revision 27

> ...to be continued

### Revision 41

> Moved some declarations from patch.c to patch.h so they can be shared with my
> XML patch loader.
> Also merged cheat finder WIP into the project.

### Revision 42

> Updated the changelog (not used to do that yet).

### Revision 44

> Updated devblog.txt as nvm info was a bit wrong and added serial number info.

### Revision 45

> Added plugins dir and dev9linuz

### Revision 60

> Finally fixed the finder...

### Revision 63

> Alignment fix

### Revision 67

> Performance Counter registers

### Revision 70

> EE double branch doesn't crash now.
> PHMADH fixed (maxpayne)

### Revision 73

> Clean up old files

### Revision 74

> Initial support for for Linux builds.

### Revision 78

> More linux compat changes

### Revision 79

> fixed typo

### Revision 80

> More linux work - recompilers and gui is left.

### Revision 83

> updated for new files

### Revision 84

> Blockdumps now the same name as used ISO

### Revision 86

> superfisherman

### Revision 95

> Updated patches to support fastmemory and roundmode options.

### Revision 96

> ee fpu prob (summoner1 legs)

### Revision 99

> Changed a bit zero's additions to the pnach reader so the can be called from the
> xml loader. Added fastmem and roundmode parsing to the xml loader.

### Revision 101

> unpack/vurec fixes

### Revision 104

> cop2 bug (truncate rounding)

### Revision 105

> roundmode default values

### Revision 108

> bad spu2 call

### Revision 110

> made a copy

### Revision 112

> roundmode patch option

### Revision 115

> Whiplash sse fix

### Revision 118

> whiplash sse fixes, vif1 stall fix

### Revision 119

> crc functionality for the gsplugin, vuskipping bug, gui

### Revision 120

> crc functionality for the gs plugin, vuskipping bug, gui

### Revision 121

> auto ffx hack for mtgs

### Revision 123

> auto ffx hack for mtgs

### Revision 124

> Patches via BIOS

### Revision 125

> Patches via BIOS

### Revision 126

> vurec bugs:
> mgs2 teleportation, crazy taxi, dropship, sensible soccer (although still a
> little buggy)

### Revision 127

> TLB Cache

### Revision 128

> TLB Cache

### Revision 129

> MCD Speedup

### Revision 131

> More linux compat

### Revision 133

> Almst all recompiled x86 code is in x86 folder/Linux compat

### Revision 135

> minor fixes to vc2003 proj file

### Revision 136

> more linux stuff

### Revision 137

> Fixed the VIF stall on end problem

### Revision 138

> Fixed the VIF stall on end problem

### Revision 139

> midnight club/malice crash fixes

### Revision 140

> Few Vif Changes, Added MFIFO Vif Stalls (Dark Summit)

### Revision 141

> Update from main branch

### Revision 142

> new vif stall fixes from ref

### Revision 143

> compilation errors

### Revision 144

> enable vurec in release builds

### Revision 146

> ffxhack for mtgs problems / vurec regression (vampire night)

### Revision 149

> frame limiting/ffx crcs/disabling screen saver

### Revision 150

> ffx crcs/screen saver disabling/frame limiting

### Revision 151

> Patch Browser crash fix

### Revision 152

> Patch Browser crash fix

### Revision 153

> added more ffx crcs and frame limiting stuff

### Revision 155

> Syphon Filter Filling Write fixes

### Revision 157

> pcsx2 debugging changes (by ibrown)

### Revision 158

> delete all of the old pcsx2 codebase
> 

**[sllp2...](https://code.google.com/u/108726829369533908146/)**
> 
> great

### Revision 159

> pcsx2 0.9.3 and a lot of other additions

### Revision 164

> turn recompilers on for default

### Revision 165

> Fixed compilation problem

### Revision 167

> zerogs crashing bugs

### Revision 168

> zerogsogl x86-64 bug

### Revision 169

> small build changes

### Revision 170

> vif bug

### Revision 173

> linux peops spu2 defaults to alsa (by popular demand)

### Revision 174

> temp linux zerogs crashing

### Revision 175

> zerogs ogl bug fixes. ffx won't crash anymore and textures will be better.
> thanks to BirdFuzz for pointing the errors out.

### Revision 176

> added the 4096 pad for the mtgs buffer as suggested by BirdFuzz instead of 3
> byte transfers (which are slow)

### Revision 177

> reverted back to 3 byte copy

### Revision 179

> fixed windows build

### Revision 181

> readded debugger fixes from ibrown

### Revision 182

> fixed a small rec bug - ffx ingame should be fine now

### Revision 183

> fixed a number of gtk crashes in the debugger display and re-enabled the logging
> options window

### Revision 186

> 0.9.4 release

### Revision 187

> 0.9.4 release

### Revision 188

> bilinear filtering bug

### Revision 189

> linux fixes (thanks to birdfuzz)

### Revision 190

> StartPerfCounter had trailing reference on release builds

### Revision 193

> added sse3 enable option

### Revision 194

> removed padwin from builds

### Revision 195

> TLB Slowness bug, caused by VU memory check/clearing
> Faster now, not sure on the physical impact (probably nothing!)

### Revision 196

> tlb real fix for the speed issue (thanks to refraction)

### Revision 198

> minor changes

### Revision 199

> zerogsogl: glew initialized too early (thanks to BirdFuzz)

### Revision 201

> reverting back

### Revision 203

> added better cpu detection support for linux

### Revision 204

> zerogs fixes

### Revision 205

> zerogs dx 0.97.1 and a few linux changes from ibrown

### Revision 206

> forgot to enable sse2

### Revision 207

> FFX Blue screen fix.  as a bonus it gets Gitarooman back to the best state it
> was in when the patch worked, without killing katamari! result.

### Revision 208

> bios renaming prob in config

### Revision 209

> forgot some  fx files for opengl

### Revision 210

> supervu fixes for katamari (superman returns still broken)

### Revision 211

> eerec bug (socom)

### Revision 212

> vurec NaN handling changed (we love katamari fixed)...... might break a lot of
> games

### Revision 213

> FPU value clamping

### Revision 214

> Made a new framelimiter code. It seems way more stable than the old one, and it
> doesn't seem slower. There's also a change in thep roject file to make the .pdb
> files go together with the exes in bin/.

### Revision 215

> Added an option to customize the framelimiter limit (as requested by bositman).
> NEEDS LINUX SIDE IMPLEMENTED IN THE DIALOGS AND LOAD/SAVE SETTINGS.

### Revision 216

> new frame limiter was sleeping too much

### Revision 217

> zerogs linux GUI ehancements (from Barius)

### Revision 218

> cleaned up some iFPU changes

### Revision 219

> Properly fixed the framelimiter slowdowns. Now the speed drops are almost null,
> as they should be.

### Revision 220

> Changed the frameskip code to a cleaner (but more limited) one. It hasn't been
> too much tested and needs improvements I will do later based on feedback.

### Revision 221

> changed some things which made the release version actually run a lot slower
> than the dev build, silly really!

### Revision 222

> Updated version number for revisions following the release of 0.9.4

### Revision 223

> Various timing changes to reducing passing about of values.
> Counter fixes for the KH eye issue, Shadow Hearts hang, possibly Grandia 3 hang,
> maybe others too. (and proper FFX loop fix, instead of my original hack :P)

### Revision 224

> cleaned up files from previous release, readded spu2 interrupt handling, and
> added counter changes to ipswhw.c, also added a vunan handling patch option
> (enabled by default)

### Revision 225

> forget some reverts

### Revision 226

> reverted a revert

### Revision 227

> turn off vunan handling for default

### Revision 228

> Rectify bug i made

### Revision 229

> Fixed USB Timing, shouldnt miss keys now

### Revision 230

> slight change to how the EE counters reset the counter on target, seems to help
> videos a bit (Guitar Hero video no longer freezes)

### Revision 231

> whoops forgot somet

### Revision 232

> uff, ill remember everything one day. Forgot the USB timing trigger

### Revision 233

> More fixes, rethought my KH fix, was barking up the wrong tree, it was cdvd
> timing.  Fixed some other overflow issues and checked some things on my PS2.

### Revision 234

> fixed some crashing with the Network Access Disc

### Revision 235

> fixed mistake in interrupt changes

### Revision 236

> more misc counter fixes for various video issues etc.

### Revision 237

> reverted back to fpu regcaching, added a nan handling patch to FPU (combined
> with vunanhandling)

### Revision 238

> Changed FPU clamping so katamari still works but so does tekken 5, gitarooman
> etc.  Also removed the disabling counters on 0 target as tekken 5 seemed to not
> like it.

### Revision 239

> Fixed ffx, was me being a plum, 0x10 is the IOP target interrupt flag, 0x100 is
> for the EE Counters!

### Revision 240

> couple of mods to the timing changes (not 100% sure on the effect, what ive
> observed its for the better), implemented a more logical method of cdvd timing
> which wont make x24 cd reading 6 times faster than a dvd at x4 :p

### Revision 241

> Extended the DMA logging a bit on IOP, re-enabled the EE dma logging

### Revision 242

> zeropad 0.2 - linux joystick support

### Revision 243

> cleanup

### Revision 244

> failed pad ff

### Revision 245

> zeropad minor bugs

### Revision 246

> small but with zeropad

### Revision 247

> forgot something

### Revision 248

> zeropad x86-64 compilation bug

### Revision 249

> bug with zspu2 that would cause it to freeze on close

### Revision 250

> Updated psx counter logging in register dump so it can read the 64bit values and
> has some description

### Revision 251

> Removed most of the warnings when compiling. Going through the warnings I
> noticed two buts with counter code, and a but in the &quot;Lock pages&quot; privilege
> setting code.

### Revision 252

> Fix for We love Katamari bad textures

### Revision 253

> unbroke the linux build and reverted other stuff that shouldn't have been
> touched in rev251

### Revision 254

> joysticks should be opend as readonly

### Revision 255

> zeropad uses SDL now

### Revision 258

> fixed broken saved states for old versions, zeropad was broken under windows,
> updated some files...

### Revision 259

> bad SDL include?

### Revision 260

> Unscrewed again what zero screwed up, evidently he cant read english comments.
> Spanish next time? maybe some italian? how about a touch if hebrew.

### Revision 261

> initial fps2bios, this includes some mods from Ian Brown. the bios does even
> boot the pcsx2 at the moment

### Revision 262

> forgot to delete something...

### Revision 263

> bad makefile

### Revision 264

> new loadcore

### Revision 265

> Added an optional function to the spu2 plugin interface so I can read the IOP
> cycles var from spu2.
> I use it to improve the sync between the emu and the spu2 by calculating the
> elapsed time also on register accesses.
> The function is optional so older plugins still work fine, and only called once
> every &quot;open&quot; so it doesn't make anything slower.

### Revision 266

> fps2bios: better loading of modules

### Revision 267

> fps2bios: fixed several bugs in loadcore module

### Revision 268

> Added a check to the &quot;superVU&quot; recompiler to stop Dirge of Cerberus from
> crashing: a function was trying to use an uninitialized pointer.
> This check could be avoided by properly initializing the values but I don't know
> where would that be.

### Revision 269

> better fix for FF7: DoC, the start PC was outside VU memory range, now wrapping
> it around the memory size.

### Revision 270

> fps2bios: restructured the ee kernel... doesn't compile yet\n

### Revision 271

> fps2bios: forgot some files

### Revision 272

> fps2bios: more work on the EE kernel

### Revision 273

> fps2bios: forgot a file

### Revision 274

> fixed some weird ffx bug, reverted VUSkip back to the original working version

### Revision 275

> Couple of counter gate fixes to stop normal updates of them.  Fixed a vif stall
> issue, jiggled some mfifo stuff about to improve how it works slightly and
> reduce the amount of silly condition checks needed

### Revision 276

> General MFIFO tidy up, removed pointless code (that should never be
> reached/used) fixed a couple of bugs while i was in there. One caused a garbled
> block in the top left of psychonauts videos.

### Revision 277

> Reverted SPR change for MFIFO timing, Tekken 4 hated it :(

### Revision 278

> Little tidbits (unimportant) and a fix for vif mark stalls on tags (neopets)

### Revision 279

> idiotic mistake by myself causing tenchu to loop

### Revision 280

> Small fix for GT4 crashes (only works with zerogs)
> Small change to reduce timer checks (prolly does nothing)
> put the reg freezing where its actually needed, instead of guessing.
> (centralizes it a bit)

### Revision 281

> whoops forgot to revert something during my testing.
> btw last commit had some pad calls removeed too as they were obsolete, 1 being
> left in as it was calls for escape, gs shortcuts etc

### Revision 282

> yes, i am mentally dwarfed

### Revision 283

> dont do drugs kids.  oh and i forgot some for vu0, corrected stuff i did in
> normal calls when it shoulda been rec code.

### Revision 284

> okay thats me done now

### Revision 285

> Created VS2008 project files from all the 32bit project files included in the
> default pcsx2 solution.
> 
> Also included a small optimization change to avoid meaningless calls to
> WaitForSingleObject. As far as I can see it's completely thread-safe (one end
> only writes and the other end only reads), but I'm not completely sure if it
> will give any reasonable speed improvement. Anyway it's there.

### Revision 286

> unbroke some stuff and add a forced check for regs

### Revision 287

> Moved a couple of things around, fixed a couple of bugs i made, removed some
> unneeded/duplicate checks

### Revision 288

> other additions (had to do an svn update, was outdated :( )

### Revision 289

> it is NOT obsolete

### Revision 290

> slight reorder on zero's request

### Revision 291

> revised some of my changes a bit (after some profiling) performance seems to
> vary game for game, the killer is cos we are using memcpy_fast, freezing them
> MMX registers so often murders it on some games.

### Revision 292

> fixed linux compilation problems

### Revision 293

> I know this wasn't really a &quot;bug&quot; as it wasn't executing anything at all, but
> now that I saw it, I don't see why should I leave it as it was...

### Revision 294

> fixed a couple of crusty rec bugs thanks to Rama1

### Revision 295

> giga missed one xD fixed a potential crash or two myself

### Revision 296

> fixed a couple of freeze issues i had still

### Revision 297

> fix for GH USA, was crashing.  Moved sif freezing to where its needed on SIF1,
> its not required when called for the IOP (which SIF1 does most)

### Revision 298

> removed the forced &quot;default&quot; inline use, now using any suitable, provides a tiny
> boost in speed.

### Revision 299

> DMC1 fix, didnt work before on some games, now it does, wierd!

### Revision 300

> Mojo Ribbon fix

### Revision 301

> Silly bug which broke tokyo road race

### Revision 302

> fix for the other versions of DMC1 :p

### Revision 303

> fixed a small silly bug

### Revision 304

> changed the pad thing back in winmain. anal people (aka emwearz) decided hed
> have a problem when using lilypad

### Revision 305

> couple of changes to make doubly sure counters start right etc and alert me
> (sorry if it floods on some games), accurate cycle counting to next interrupt
> too.

### Revision 306

> A few speedup hacks now selectable via Config-&gt;Speed Up Hacks (original eh :P)
> Thanks to Rama1 for those.

### Revision 307

> missed part of the hack, rama's fault ^_^

### Revision 308

> some test counter changes with some debug notes

### Revision 309

> Added the fantastic new patch browser and memorycard browser as written by
> ihateregisterin. Good job man.  Oh and disabled one of my debug messages, seems
> it really slows the bios xD

### Revision 310

> jiggled some stuff about and took out some dupe code in vif unpacks, saves
> approx 25,000 cycles per frame in 3d. also along the lines ffxii videos got
> smoother too so, good day for reffy! fixed a couple of little bugs too.

### Revision 311

> Fixed a small bug i made when data was left over. didnt increment dest

### Revision 312

> Fixed a couple of other bugs and an old bug where the destination wasnt being
> incremented properly on split transfers.

### Revision 313

> small fix (dark summit)

### Revision 315

> Couple more unpack fixes. Sensible Soccer looks perfect when interpreting V3-8,
> but SSE is broken. Looks less spikey than it did now anyway!

### Revision 316

> Fix for Shox + Whiplash regressions

### Revision 317

> Fixes sector reading problems on when using cd reads (growlanser games + simple
> series games)

### Revision 318

> small detail missed, not sure how important it is, but id guess it helps towards
> the sync/jumping of sound

### Revision 319

> changed version number to accomodate the change, which is reported to help some
> skipping voices/sounds

### Revision 320

> Improved SPU2 timing sync a bit without hindering speed (like before) makes the
> FFXII videos stutter less again, DMC (U and J) not loading seems related, but
> that seems ok in this rev

### Revision 321

> was a bit too generous with the cycles, WA5 didnt like it.

### Revision 322

> Worked out my timing issue. needs new zerospu2 with dma timing changes (next
> revision)

### Revision 323

> Some means of DMA timing in there now, some games were triggering too fast now
> async gives cycles more often.

### Revision 324

> im committing this fix, needs to be done, but wild arms 5 is strange, different
> pc's show different results

### Revision 325

> Rewrote my Hsync/Vsync code, improves sync on streamed videos and realtime
> FMV's, also reduces graphical anomolies (flickering on Wild Arms 5).
> Tweaked my SPU2 async changes, Also added an option to the speed hacks for
> tighter timing, which stops the jumping/freezing in FFXII videos.

### Revision 326

> fix for memcard saving since new interface, never remembered the new selections.

### Revision 327

> i cleaned a comment out like a spaz, and it broke vsync completely xD

### Revision 328

> sorry bosit :( ill remove them counter printouts :(

### Revision 329

> some more counter changes, mojib ribbon seems to like them (at least here)
> should help those picky games which constantly reset the hsync counter (dmc/wild
> arms 5)

### Revision 330

> Fixed a PREVH, had the wrong shuffle codes. (king kong corrupt text)
> Disabled QFSRV, most videos are 10-30% faster interpreted! itll do till it gets
> fixed properly.

### Revision 331

> Improved DMA timing, should help with wild arms 5, DMC, Mojib Ribbon etc, the
> picky ones, you know :p

### Revision 332

> removed a statement which did nothing but made the sound more choppy at high
> speeds, thanks to rama and his hacking for finding that :p

### Revision 333

> Fixed a bug causing games that use Counter Gates to lock up/not load.
> (Beatmania, possibly DDR games too)
> Adjusted some more spu2 related stuff, removed some old code which shouldnt have
> been there!
> experimental changes to GS interrupt stuff, shouldnt break anything.
> got rid of some pointless code on vif1 unpacks.
> came across a wierd situation with TTE on DMA's, trying soemthing, seems stable
> on my games:p

### Revision 334

> stopped it logging sound constantly when you have logging on in debug.  Was
> driving me bonkers! :P

### Revision 335

> just a small bug, probably not used very often.

### Revision 336

> stopped public release builds from forcing the recompilers regardless of
> setting.

### Revision 337

> &quot;fixed&quot; the vs2008 project file based on rama's suggestions (I don't knwo if
> they trul fix the problems but whatever...).

### Revision 338

> changed how a few IOP counter things work, reverted one of my VIF changes and
> fixed another possible Unpack situation i hadnt accounted for.
> Oh and the best news, SIF timing now exists, you know what that means? yes,
> Okami no longer needs a patch

### Revision 339

> Fixed SIF bugs introduced in Persona, also reverted the VIF change that caused
> problems with the graphics.
> Fixed savestate loading in MTGS thanks to Rama1.
> Tweaked the MCD manager so it doesnt infinate loop in places, also no longer
> auto populates the list if the memcard is corrupt, which caused it to crash.

### Revision 340

> DMC didnt like the persona changes, so did a rethink ;p

### Revision 341

> Quick! Look behind you! a 3 headed monkey!

### Revision 342

> small error in unpacks, not sure how major it was.

### Revision 343

> reverted something i missed when reverting some path3 mask changes, so the
> people using speed hacks leave me alone to chase REAL bugs.

### Revision 344

> cleaned up some of the defines in common.h for v/hsync. uncommented some code
> which shouldnt have been commented for vsyncs, was causing supersonic speeds on
> boot and probably throwing all that hard work out :p

### Revision 345

> small adjustment to h/vsync things. fpu clamping fix for NFS Carbon which was
> crashing, managed to do it without breaking katamari, bet smth broke tho lol

### Revision 346

> Path 3 transfers now only use interleave mode if Path 3 Masking is used. This
> stops Tekken Tag from randomly crashing (hopefully)

### Revision 347

> slight change to the interrupt status on cdvd

### Revision 348

> Ignore this commit. It was just a test.

### Revision 349

> IPU fixes. Corrected bitstream data positioning and removed redundant code.

### Revision 350

> fix for zerospu2 savestates

### Revision 351

> FFX video fix, reminents of stuff which shouldnt be there ;p

### Revision 352

> added some code for easy profiling of changes on the EE. can be enabled by
> uncommenting the #define EEPROFILING in r5900.h

### Revision 353

> removed MMX freezing on IPU as its no longer used

### Revision 354

> SIF now uses normal memcpy's as it seems to take up less cpu time.

### Revision 355

> Very small misc changes,mainly in plugin about boxes and 2 pcsx2 console
> messages

### Revision 356

> fixed slight overlap on &quot;Greetings to&quot; text

### Revision 357

> Fixed the broken fixes,sorry :P

### Revision 358

> Cleanup in docs: Removed old and unused docs while adding the new ones
> Reduced compiling errors: Used #pragma warning(disable:4996) to ignore the
> stricmp deprecated warning
> A couple of small fixes in Memcard viewer
> (thx gigaherz and refraction)

### Revision 359

> Deleted old txts

### Revision 360

> Applied a patch from Pontifice with an improvement on the patch engine which
> adds supprot for using codebreaker &quot;raw&quot; codes directly in the pnach.
> 
> [23:43] &lt;Pontifice&gt; its backward compatible, to use new codes you must use
> something like patch=1,EE,400A0000,extended,00DE0002
> [23:44] &lt;Pontifice&gt; where 400A0000 00DE002 would be the original RAW codebreaker
> code

### Revision 361

> He forgot to change a few var types before diff'ing.

### Revision 362

> Improved vu skipping and frame skipping. frame skip changes by myself to make it
> less jerky (more useable), vuskip changes by rama to cut down black screen
> problems.  Frame skip still needs some tweaking, will work on it later.

### Revision 363

> More codebreaker code support from pontifice. He said the few code types
> remaining don't make sense in pcsx2.

### Revision 364

> Re-enabled &quot;Denormals are Zero&quot; for the recs.  Seems to cause huge speed boosts.
> for example Persona 3 went from 50fps on my rig to 103fps. reported the suikoden
> games are now quicker. Also enthusia doesnt have invisible wall problems. Could
> help with many misc FPU problems.

### Revision 365

> disabled denormals are zero on the VU's for now (thats the one that speeds it up
> :( ) will probably add it as a hack option, tho it shouldnt be, the ps2 takes
> denormals as zero :/

### Revision 366

> Reverted something which caused sound glitches, still not 100% sure its how it
> should be, will look in to it.

### Revision 367

> GUI changes by bositman

### Revision 368

> Fixed some problems with MAC/Status Flag settings on VU. Fix list
> 
> Sega Tennis - SPS
> Dark Cloud 2 - SPS
> Crazy Taxi - SPS
> Metal Gear Solid 3 - Falling Through Floor/Stuck In Trees
> Tekken Tag - Stretchy Crowd
> 
> 
> Possibly more, testing as much as we can :p

### Revision 369

> Just a few changes to make RSQRT more accurate (Tales of Legendia), avoided some
> bugz in DIV/SQRT/RSQRT, n made others :p

### Revision 370

> fixed some of the bugs i made, some changes by gabest in here too :)

### Revision 371

> Fixed dark cloud 2 missing text, some vurec changes by Gabest.  Reverted one
> change from using the normal memcpy all the time as it uses SSE, we dont account
> for this.

### Revision 372

> Fix for GT4 darkness

### Revision 373

> Normal RSQRT fixed by gabest, the mans on fire :p

### Revision 374

> Fix for God of War 1 &amp; 2, its not perfect, some FPU errors still, but a massive
> improvement.  Fixed the overbright bug in some games (hopefully), removed the
> annoying messages that flood the console.  Note: green screen on GoW is a GSDX
> problem, use software mode or ZeroGS

### Revision 375

> couple of WIP FPU changes.

### Revision 376

> Fix for Donald Duck crash, some changes by gabest adding more SSE4 functionality

### Revision 377

> Fixed remaining Woody Woodpecker crashes. Oh and the MGS3 crash ;)

### Revision 378

> Massive update of the GPL license headers. I don't know if I missed something,
> but I hope not.

### Revision 379

> Sorry I had DAZ enabled in my local copy and it slipped in.

### Revision 380

> updated some more licenses.

### Revision 381

> Added some source-level configurability to the paths... hope didn't break
> anything ;)

### Revision 382

> allow also changing &quot;inis&quot; path.

### Revision 383

> tiny bug

### Revision 384

> fixed a typo which could have potentially slowed down the emu. Thanks goes to
> cottonvibes for that one!

### Revision 385

> Different version of pcsx2 with recompiler only. Supported compilers include VS
> 2008 and up. WIP

### Revision 390

> commenting out unneeded rpsxBASIC

### Revision 392

> got rid of abs error

### Revision 393

> changed qword to xmmword to fix gcc errors on newer distros

### Revision 394

> compilation problem

### Revision 396

> more asm fixes

### Revision 398

> Using standard SVN folder structure

### Revision 400

> Moving old pcsx2 src to tags

### Revision 401

> Moving pcsx2v2 to branches

### Revision 402

> updated GSSoft code to compile to help developing fpsbios under a virtualbox vm.
> Does not work properly yet, but it compiles under xubuntu 8.10. Only useful for
> devs.

### Revision 403

> change to allow compilation on latest linux. Only tested on xubuntu 8.10, 32 bit
> so far.

### Revision 405

> added gsdx, xpad, cdvdolio

### Revision 413

> that didnt go right :P

### Revision 426

> Should be the last of the trunk, gotta finish the branches/tags, but thats the
> main bulk transferred.

### Revision 427

> drk||Razi's bm test, apparently an old version, storing here for archiving sake

### Revision 431

> Removed &quot;Pg&quot; from filenames and project names.  Removed &quot;Vtlb&quot; from build target
> names and pcsx2.exe (so the new pcsx2.exe is the same as the old pcsx2pg-
> vtlb.exe)

### Revision 432

> Work on getting everything compiling properly in Linux.

### Revision 433

> Updated logo to remove the &quot;Playground&quot; stamp :) Welcome aboard guys!

### Revision 434

> Fixed release mode target for pcsx2_2008.sln (it was defaulting to debug after I
> renamed the project targets)

### Revision 435

> Remove anything saying Playground from the Linux version. Minor change to the
> Linux cpu code.

### Revision 436

> Pointed pthreads Intermediate folder to a location other than Pcsx2's.  This
> resolves some linker warnings and other build issues.

### Revision 437

> ZeroSPU2: Fix the mixer issue properly, and get rid of the temporary code I'd
> added back in.

### Revision 438

> Tweaked the Game Fixes GUI slightly so it was less ugly, buttons were hanging
> off the edge etc.

### Revision 439

> - renamed pcsx2pg.ini to pcsx2.ini
> - made pcsx2 to default to MTGS mode &quot;on&quot; instead of &quot;off&quot;
> - renamed &quot;Mega VU&quot; recs to &quot;Micro VU&quot; recs since the team thought &quot;Mega&quot;
> sounded lame ;p

### Revision 440

> minor update - i forgot to rename a few things

### Revision 441

> Reformat CDVDiso's code, and get it to use a real ini file instead of writing
> inside one of the plugins binaries. Prep work for hunting down some bugs and
> modernizing it that I've been procrastinating about doing.

### Revision 442

> CDVDiso: Add break statements.

### Revision 443

> Linux: Reorganized the files to a somewhat familiar file structure. Adjusted
> some Linux code to be closer to the Windows version.

### Revision 444

> Fixes some various compilation problems (people without TortoiseSvn installed
> won't get errors anymore)

### Revision 446

> Linux: Some cleanup on the Linux headers as followup to r443.

### Revision 447

> Modified the build system so that both the original and new &quot;revisioned&quot; copies
> of EXE/DLL files are copied into the target build folder.  Example: When
> compiling Release, pcsx2.exe will always reflect the most recent successful
> compilation.
> 
> Fixed COP0's recompiled branch instructions (BC0F, BC0T, etc) -- the conditional
> was not implemented correctly (thanks to Refraction for spotting that one).
> 
> Used a better method of clearing the errorlevel during the Pre/Post Build steps.
> Should be a little less error-prone (pun?)

### Revision 448

> Linux: Save slots are now disabled in the menu unless a) a game is running, and
> b) it was saved with the same game as you are running. So you should now be able
> to tell at a glance which slots you've used. Experimental...

### Revision 449

> CDVDiso: Add the ability to create block dumps to the Linux port.

### Revision 450

> Hmmm... I remember adding this to svn. Oh well, it's in now.

### Revision 451

> Yay! Fixed a memory corruption bug in the SuperVU that caused several &quot;VU-
> intense&quot; games to crash randomly: Tekken 5, Persona 4, and God of War to name a
> few.
> 
> Changed the Hw FiFo to use what should be a more correct register addressing
> scheme.  The entire contents of each page of the FIFO is mirrored into the
> lowest register(s).  For example, any address between 0x10006010 and 0x10006ff0
> should always be treated as address 0x10006000.
> 
> Code cleanups and minor optimizations to hw.cpp, FiFo.cpp, and gs.cpp.
> 
> Added some additional utility functions to the Path namespace, for splitting
> paths into files/folders parts.

### Revision 452

> - fixed a warning from last revision
> - made &quot;framelimit&quot; mode default, instead of &quot;normal&quot; mode (was discussed by
> team)
> - some more microVU rec work...

### Revision 453

> Fixed a foopah in r451 that caused most games to run at PAL framerates and
> timings.  Oops, heh.
> 
> Squashed another race condition in the MTGS; this one when hitting escape to
> close the GS window (very rare).

### Revision 454

> Fixes for Fatal Frame VIF errors and FF7 DoC grey screens. Experimental VIF
> timings included

### Revision 455

> Small bug in the new VIF timing i forgot to fix :P

### Revision 456

> Added NTFS compression to the memcards folder and any memory cards used from
> pcsx2.  Most memory cards compress exceptionally well (from 16M to 3M
> typically).
> 
> Also in this commit: Some minor code cleanups to sio.cpp, and added some missing
> setup code to the Iop Counters savestate loader; psxhblankgate and psxvblankgate
> weren't being re-initialized.

### Revision 457

> Helps if I add all the files.. &gt;_&lt;

### Revision 458

> Removed various references to &quot;Playground&quot; in plugins and dialogs.

### Revision 459

> Added preliminary hotswapping and &quot;Memorycard Not Present&quot; support to the SIO.
> Among other things, this fixes memcard problems when using savestates, where-by
> some games would fail to recognize that the memory card had changed.  So those
> of you with savestates for games that refuse to save to a newly-formatted
> memcard, this *should* allow you to save now. :)
> 
> Added several new files to organize some large files: HwRead.cpp, HwWrite.cpp,
> MemoryCard.cpp, MemoryCard.h.

### Revision 460

> Changed the Magna Carta gamefix to something more plausible.
> Thanks to tmkk for spotting this :)

### Revision 461

> A new VU MIN / MAX code by Nneeve allows more games to use DaZ on the VUs.
> We'll test if any game still needs DaZ off, and if not so, make that default to
> on.
> 
> DaZ is a more correct behavior for the VU's, and only bugs prevented it from
> working as expected.
> 
> Thanks to Nneeve for his hard work :)

### Revision 462

> Removed my VIF tests, put some other means of protection in place that seems to
> work. Should fix  Issue 22  which was introduced in r454.  Also fixed a vif mfifo
> bug which has been there god knows how long..

### Revision 463

> Re-Added eol-style:native properties to the repository.  The settings got lost
> when we merged from Playground to Official.
> 
> Added interface.cpp (plugin/pcsx2 interface) and savestate.cpp to SPU2ghz, to
> help clean up SPU2.cpp.

### Revision 464

> Removed VSync INTC timing hack, could possibly sort others too

### Revision 465

> SPU2ghz: Bugfixed the update of the ENDX flag; fixes Summer Heat Beach
> Volleyball.  Added afxresmw.h to the SPU2ghz project, so that VS Express folks
> can (hopefully) compile it now, relatively hassle free.
> 
> Reverted the Pg icon back to the Official Pcsx2 &quot;2&quot; icon.

### Revision 466

> some microVU work

### Revision 467

> Bugfixed the Elfloader; resolves a bootup crash in Psychonauts.
> 
> Renamed MemoryAlloc to SafeArray, and added linux files to the Win32 solutions
> (they're disabled, so they don't compile or anything -- I just needed them in
> the solution so that I can more easily update Linux code when I make API changes
> to the GUI)

### Revision 468

> Let's see: Fix Linux build so it compiles, both under normal and devbuilds. Add
> the ZeroGS patch for SSE2, and preliminary work on the configuration issue. Get
> build.sh postix compliant. And let's not feed C++ strings to WriteLn.

### Revision 469

> GSdx software renderer speed-up, using xbyak to JIT compile a few things, more
> to follow.

### Revision 470

> SPU2ghz: Significant overhaul of the volume system!  Volumes for most games
> should be much more accurate now, and distortion greatly reduced.  This is still
> a work-in-progress, and I intend to follow up with another commit soon that
> should improve performance in a few areas, improve overall audio quality and
> (hopefully!) fix up the Special Effects system as well.
> 
> Pcsx2: This time the Pg icon really has been replaced/reverted to the original
> (dunno why my last attempt didn't commit, oh well).  Also improved the syntax of
> the SourceLogs; fixing if/else statement scoping problems.

### Revision 471

> SPU2ghz: Reverted an experimental ASDR slider that broke way more than
> expected.. &gt;_&lt;

### Revision 472

> LilyPad 0.9.9, more or less

### Revision 473

> SPU2ghz: Corrected another ADSR bug that muted audio in Shadow of the Colossus;
> implemented some minor speedups.

### Revision 474

> Various minor cleanup. Get rid of those annoying extra newlines in Linux.

### Revision 475

> LilyPad: Hack to put save state number in window title, can set sensitivity of
> multiple bindings at once, fixed issues with displaying disconnected devices,
> some random code cleanup.

### Revision 476

> Minor changes to GSdx and fixed the SSE2 compiling error.

### Revision 477

> Fixed Fatal Frame once and for all due to a DMA issue which it shouldnt have
> been doing ;p Also fixed the COP0 condition for the Recompiler and Interpreter,
> this was stopping Mojib Ribbon and Shadow of Colossus (after the Fatal Frame
> fix) from running. Int some how worked but it was wrong lol :P
> 
> Also fixed some Copy n Pasta typos

### Revision 478

> minor microVU rec changes
> 
> note to pcsx2 users: for those that still don't know, these are new VU
> recompilers i'm working on. They're not working yet, and won't be for at least a
> few months. So don't expect noticeable changes when i update microVU stuff,
> since currently they're not being used (when they're in a semi-working/usable
> state, i'll be sure to put a note in the revision message ;p)

### Revision 479

> ZeroGS: Change the OpenGL conf screen to have radio buttons for No interlacing,
> Interlace 0, and Interlace 1, and save all 3 values properly. ( Issue 26 )

### Revision 480

> Small hack (possibly) so the Katamari games boot from &quot;Run CD/DVD&quot; Fixed SRS so
> it doesn't hang on loading ingame 3D (please report any broken games), also
> moved one of the hwRead case statements for SPR logging.

### Revision 481

> Disabled a default EE Rec option, which shouldnt have been on in the first
> place, fixes Enthusia freeze up (maybe others that froze in 3d)

### Revision 482

> More cleanup on Patch.cpp.

### Revision 483

> No wonder snapshots didn't work, the directory is not there. Renamed &quot;snap&quot; to
> &quot;snaps&quot; for GSmakeSnapshot.

### Revision 484

> GSdx: more JIT code and a little clean-up

### Revision 485

> Linux/Plugins: Use spu2ghz's noise rng in ZeroSPU2, clean various plugins before
> compiling them, put in better default values for the Linux port when
> configuring, and go into pcsx2 after configuring for the first time, rather then
> quitting. Oh, and disable the debugger for the moment in Linux.

### Revision 486

> Linux: A bit of work on memcard support in Linux. Disabled for the moment
> because it seemed like the emulator wasn't seeing memcards being swapped till
> after restarting pcsx2, and I was worried about memcard corruption. I also made
> it put in default values for memcards if you didn't have them in preferences
> already.

### Revision 487

> Initial Revision!

### Revision 488

> Edited wiki page through web user interface.

### Revision 489

> Implemented a hackfix for FFX (I hate this game lol) also fixed a bug in VIF i
> think i introduced during some tests.

### Revision 490

> Slight modification to the MFIFO's to prevent potential situations which could
> cause bad data to be copied.

### Revision 491

> Linux: Moved the new memcard work to separate files, and enabled it, as it seems
> to be about as safe as switching memcards in the Windows port. Cleaned up
> Linux.h a bit, and started a bit of work on the debugger.

### Revision 492

> ZeroGS: fix up the dev build so it works, fix a typo in configure.ac that could
> cause compilation issues, and bring in a fix of zedr0n's for newer Cg versions
> when in dev mode.

### Revision 493

> Fixed an issue which caused savestates (or escaping) to freeze up the emu if
> MFIFO was in use

### Revision 494

> Whoops, overdid that a bit (thanks for pointing it out Bositman :P)

### Revision 495

> ZeroGS: Commit Zeydlitz's bug fix from  Issue 11 , which seems to resolve most
> problems with double images when antialiasing is on in the OpenGL version of
> ZeroGS.

### Revision 496

> xpad: compatible with pcsx
> GSdx: minor optimizations, +crcs

### Revision 497

> SPU2-X: Introducing the new SPU2-X!  After some talk with Gigaherz, It was
> decided to branch and rename Playground's mod of SPU2ghz to SPU2-X.  This commit
> isn't just a copy.  It includes a series of significant revisions.  The most
> notable features are:
> 
> * Working Reverb.  Yes, you heard right.  Fully and completely implemented
> reverb effects!
> * Automatic 5.1 speaker expansion.
> * Some more bugfixes to volumes.
> * All new configuration panels.
> * Improved/Bugfixed XAudio2 drivers.

### Revision 498

> coded the microVU opcode tables, this took me all-day to get right lol xD

### Revision 499

> SPU2-X: Cixed a tyop-ish error in the code that caused reverb static and
> crackling.
> Fixed savestates so that they don't return an error anymore.
> Fixed some bugs in the config box.  Some checkboxes weren't being saved and
> stuff.

### Revision 500

> Pcsx2 now correctly sends CRC info to the GS plugin when using Run-&gt;Execute to
> boot games through the BIOS.  And, Omg!  The X button in the about box was
> broken!  Thank goodness I fixed it before someone got hurt! ;)

### Revision 501

> SPU2-X: Couple more quick fixes to the config dialog box.

### Revision 502

> Updated the Copyright to reflect the passing of another year. :)
> 
> Updated the pcsx2_suite_2008.sln; changed SPU2ghz to SPU2-X.

### Revision 503

> Added GSdx to the pcsx2_suite_2008.sln.  It defaults to SSE2, you'll have to
> manually configure the build targets to use SSSE3 or SSE4 (hopefully we'll find
> a better solution to that in the near future).
> 
> Upgraded GSdx's use of svnrev to match other plugins in the pcsx2 repository; so
> that it no longer requires TortoiseSVN, and will also compile correctly from
> folders with spaces (ala '/program files/username/my documents/projects').
> 
> Removed the /3rdparty and /common folders since they aren't used anymore, and it
> was potentially confusing or misleading to leave them in since they were out-of-
> date (they were once referenced by svn:externals, and we opted out of using
> those here due to slowness).
> 
> SPU2-X: Fixed a minor overflow in the reverb that would cause infrequent
> crackles in a select few games.

### Revision 504

> GSdx: Added a GSdx_vs2008.sln file in /plugins (convenience item), and fixed the
> prebuild command to drop svnrev.h into the right location (oops).

### Revision 505

> Removing linux-specific svn property.  Will replace it with a hard copy in the
> next commit.

### Revision 506

> ZeroGS/OpenGL: Moved zlib to 3rdparty folder.

### Revision 507

> xpad: fixed dependency on obsolete /common folder. :)

### Revision 508

> xpad: gah, forgot to add in the build scripts. &gt;_&lt;

### Revision 509

> SPU2-X: Added a lowpass filter to the reverb output, which should produce more
> correct audio (still experimental).  Plus many code cleanups.

### Revision 510

> SPU2-X: Forgot a file (again).

### Revision 511

> SPU2-X: Fixed a screwup from the previous commit.  A bit of code cleanup got
> lost in translation. ;)

### Revision 512

> SPU2-X: Switched over to what appears to be a much better ADSR table (we'll be
> testing it to see what impact it has across all games).

### Revision 513

> SPU2-X: Better ADSR fix this time, by fixing some bad math on my part during the
> ADSR Decay stage.

### Revision 514

> Fixed a bug that caused MTGS to throw &quot;pure virtual function called&quot; errors on
> rare occasions, and cause crashes in Linux. ( Issue 31 )
> 
> Improved the Win32 build scripts to solve some end case scenarios on some
> systems/configs, where they would fail due to missing path separators.

### Revision 515

> Fixed a pair of bugs with flipped controls and sensitivity &gt; 1. &quot;Ignore
> keyboard&quot; removed from device list. Removed some unnecessary mouse capture code
> for mouse raw input. Renamed some options to be more user friendly.

### Revision 516

> Left axis bug with last commit fixed.

### Revision 517

> Missed an important bit of last night's build script update. &gt;_&lt;

### Revision 518

> SPU2-X: Savestates work now. :)

### Revision 519

> - Disabled all broken memory card manager options
> - Set DaZ to on for the VUs as default

### Revision 520

> VC 2008 release build no longer depends on ntdll.lib.  VC 2005 still uses it to
> shrink dll size, as it comes with VC 2005 Pro.  &quot;GS Thread updates&quot; disabled and
> grayed out for PSX emulators.

### Revision 521

> Disabled a superVU optimization that slowed down VU intense games lots.
> Big speedup for Persona4 and Tekken5 :)

### Revision 522

> Lots of work from tmkk. This update adds recompiling for several MMI opcodes,
> fixes bugs and adds SSSE3 detection.
> 
> Thanks again, tmkk! :)

### Revision 523

> A few minor changes to the Linux port, and a minor ZeroGS bugfix.

### Revision 524

> Re-enabled the superVU optimization (It had problems with FFX on non SSE4 cpus,
> likely a bug in AssignVFRegs).
> To make up for the speed loss in Tekken5 and Persona4 the vu cache size is now
> bigger.
> This means another 10% more speed for Tekken, and a whooping 30% for Persona :)

### Revision 525

> SPU-X: Major code cleanups across the board, and optimizations to the reverb
> effects generator (possibly buggy yet)

### Revision 526

> A few fixes for MMI stuff by tmkk, and disabled a logging printf in release
> builds.

### Revision 527

> SPU2-X: Some bugfixes to reverb that were introduced in my last commit.  Still
> some minor problems in this build.  I'll fix them soon.

### Revision 528

> Small change - removed 2 console logs from release builds

### Revision 529

> SPU2-X: more fixes to reverb.  Digital Devil Saga sounds a lot nicer now.
> Updated savestate revision so that loading states from before my latest
> cleanup/optimization won't crash.

### Revision 530

> Counters fix from tmkk -- a rarely used gate mode of the EE counters was being
> handled incorrectly.
> 
> Added FreezeMMXRegs to SPU2async in IopDma, which is callable directly from the
> recompilers.
> 
> SPU2-X: Fixed another reverb bug, this one put too much reverb on voices and
> sndfx.

### Revision 531

> fpu interpreter bugfix thanks to nneeve.

### Revision 532

> New Speed Hack!  And a good one!  This is an idea I had a while back, as
> implemented by Pseudonym, and is intended as an eventual replacement for all EE
> speed hacks (x2, x3, etc).  Expect huge speedups in most games way beyond even
> X3, and it shouldn't break FMVs or cause graphical artifacts either like the old
> hacks do.
> 
> Memorycard Fixups:
> * Replaced the old disfunctional memcard manager with a neat and practical one,
> with options!
> * Improved memcard hotswapping support.
> * Added memcard CRC checks to savestates, so that memory cards are only ejected
> when needed (should fix Guitar Hero problems from  Issue 32 )

### Revision 533

> Added Nneeve's fix for recMADDU (it was using the IMUL instruction which would
> have produced potentially incorrect results in rare cases).
> 
> Cleaned up some of the signed/unsigned ambiguity surrounding MULT/MULTU
> instructions.

### Revision 534

> Moved an MTGS log to help troubleshoot some kind of rare system hard-crash
> problem in MTGS, and removed an errant playground reference. :)

### Revision 535

> GSdx: upgraded the ps1 renderer to use runtime generated code, too.

### Revision 536

> Tmkk managed to fix a huge hack in the superVU delay slot handling.
> This new code properly handles these situations now, removing the need
> for the magna carta gamefix, and also fixing problems in dragon quest 8(jp).
> Thanks again, tmkk :)

### Revision 537

> Fixed a small bug in FCOR under the VUrecs, also put a hack in there for ICO to
> cure the SPS, this can be selected in the gamefixes dialog.

### Revision 538

> Added several important variables to the VIFdma savestate, relating to it's SSE
> unpacker; which should make the gifdone savestate hack obsolete (it broke
> savestates for most FMVs and some games).  Seeing how important the unpacker
> tables are, it's a miracle VIFdma ever recovered from a savestate without them
> ;)
> 
> Fixed a bug in the memorycard hotswapper.  It wasn't reloading the cards
> correctly after changes.
> 
> Improved the new INTC hack slightly, and changed its description since it's not
> quite as universally awesome as Pseudonym and I had hoped when we worked on it
> last night. -_-
> 
> Added __fastcall and __forceinline to some of the VIF's unpack functions, where
> appropriate (very small speedup).
> 
> Removed some code I added to the MULT/DIV instructions, since it wasn't needed
> afterall, and fixed some typos in vtlb's API.

### Revision 539

> Seems my last commit change didnt quite do what i expected and broke FFXII.
> Reverted it.

### Revision 540

> Linux/ZeroGS: Bring the memcard and gamefix dialogs up to date. Get rid of some
> compilation warnings on ZeroGS, and some misspellings that were bugging me.

### Revision 541

> Added some more relevant persistent state vars from the GIF to the savestates.
> There's still a known bug in the IPU's savestate however, so saving/loading
> while FMVs are playing could result in bad states (not sure when the bug
> started, and it could be very old, only noticed it today)

### Revision 542

> New svn branch: Release Candidate for 0.9.6. (designated for bugfix/stability
> patches in preparation of a proper release to supersede the ageless 0.9.4 --
> major code renovations will continue to be applied to /trunk)

### Revision 543

> minor change

### Revision 544

> Plugins: Devbuild and Debug should be separate, and let's use ZEROGS_DEVBUILD
> and not RELEASE_TO_PUBLIC in ZeroGS.

### Revision 545

> Updated version information displayed in the window title for rc_0.9.6.

### Revision 546

> Fixed two bugs in the savestates.  Older savestate versions will work now, as
> they should.
> 
> Added a queued frame counter to the MTGS to help keep keyboard input in sync
> with video output, which is needed now thanks to the INTC speedhack making the
> menus of some games run really really fast. ;)
> 
> Spiffed up the about box a wee bit.

### Revision 547

> tweaked FPU compare opcode clamping.
> this fixes a bug with Digimon rumble arena 2.
> thanks to Nneeve for figuring out the problem.

### Revision 548

> minor FMAND VU opcode change thanks to nneeve

### Revision 549

> Merged some stable bugfixes from r543-&gt;548 into rc_0.9.6.

### Revision 550

> GSdx: completed the ps1 renderer conversion for xbyak, GSRasterizer::Draw*
> functions should be next.

### Revision 551

> GSdx: forgot to disable some console output

### Revision 552

> SPU2-X: Squashed a bug that caused lots of crackle-pops on certain audio tracks
> (most obvious during the KH2 intro); LoopStartA apparently should *not* be set
> to NextA when KeyOn is issued.

### Revision 553

> Tri-Ace gamefix works again :p

### Revision 554

> Rc branch also needed the Tri-Ace gamefix fix :p

### Revision 555

> SPU2-X: Another bug stomped which caused sounds on Voice 15 to be silent
> (introduced around r511).  Affected synth music in most games that have synth
> music (Xenosagas, Final Fantasies, etc).

### Revision 556

> SPU2-X: These aren't the buildfiles you're looking for. Move along now.

### Revision 557

> SPU2-X: Added ConvertUTF.cpp (handy!), Changed instances of _T(&quot;&quot;) to the much
> less ugly L&quot;&quot;, and removed references to _wfopen.

### Revision 558

> Tagged the SPU2-X 1.0 Release.

### Revision 559

> CDVDisoEFP: I'm not sure what happened in the mists of time to this folder that
> caused all the source code in it to have the lines all become double-spaced and
> unreadable... Got rid of all the extra blank lines, and reformated.

### Revision 560

> Minor cleanups to the order in which plugin init/open/close functions are called
> (PADs are always closed before the GS now, for example, since they usually rely
> on the GS's window handle).

### Revision 561

> Linux: A little more consistancy about using the System.h wrappers, restore the
> bin symlink, and a few other minor changes to plugins.

### Revision 562

> Added some diagnostic and recovery checks to the MTGS queued frame counter, as
> per problems expressed in  Issue 49 .

### Revision 563

> FPU fixes:
> tweaked the fpu compare clamping so now gt4 works again.
> made the digimon rumble arena 2 fix into a gamefix.
> tekken 5 doesn't need a gamefix anymore.
> 
> VU fixes:
> fixed 2 opcodes thanks to nneeve.
> optimized FCOR a bit.
> changed the way ICO gamefix works so its less hacky (just always sets VI to 1
> instead of setting VI to the opposite of the 'correct' result)
> 
> General fix:
> there was some odd bug with the autogenerated TEXTINCLUDE stuff.
> if you edited a resource, it would generate
> #include &quot;afxresmw.h
> instead of
> #include &quot;afxresmw.h&quot;
> (a quotation mark was missing so you'd get compile errors)
> 
> so i fixed that ;p

### Revision 564

> Modified EE opcode table to make add/sub require sign-extended operands. This
> fixes a crash in Unlimited SaGa.
> 
> WinGUI: Fixed a minor issue when changing language.

### Revision 565

> LilyPad: Version number updated in rc copy.  Refresh device list bug on device
> insertion/removal fixed.  Attempt to resolve potential XInput/DirectInput
> infighting by deleting DirectInput interfaces to disabled/bindingless
> DirectInput devices.

### Revision 566

> minor vu changes

### Revision 567

> Not much to see here, just some patch cleanup and editing...

### Revision 568

> Linux: Get the locations of ini files for plugins mostly working again (I know
> about the USB &amp; FW stubs). ( Issue 55 ). This is still somewhat hackish; I'll
> probably be cleaning up bits later, and this does put LOCAL_PLUGIN_INIS out of
> commission for the moment. It will come back eventually. This ought to also take
> care of  issue 54 . You may need to delete pcsx2.cfg for everything to work
> properly.

### Revision 569

> Linux: Show the version number for release builds.

### Revision 570

> GSdx: vtune JIT code profiling support (somebody should implement this in pcsx2
> too, see iJIT_NotifyEvent(iJVM_EVENT_TYPE_METHOD_LOAD_FINISHED, ...), plzkthx
> :P) and other minor fixes/optimizations.

### Revision 571

> Clean up r568 a bit.

### Revision 572

> - nneeve fixed some bugs when VU extra/extra+sign clamp modes were enabled.
> - i added paths.h to the vs2008 project file.

### Revision 573

> some more vu clamping fixes by nneeve (fixes problems with the non-sse4 code)

### Revision 574

> SPU2-X: Fix for bleepy sounds in FFX / FFXII.  Apparently effects processing is
> much more sensitive to tight SPU2/IOP sync than any other part of the SPU2.
> (good to know!)

### Revision 575

> Fixed some potential dangerous situations in VU rec

### Revision 576

> Code cleanup of some VU clamp functions for SSE4, and reverted my previous
> useless commit :p

### Revision 577

> Assorted code cleanups to WinMain's message handling, and streamlined the
> language selection 'gui restart' procedure.

### Revision 578

> Fixed a minor issue in MADDiq/MADDAiq VU opcode.
> (when _Fs_ == 0)

### Revision 579

> Changed a behavior of recUpdateFlags a bit; now it also clamps results when flag
> updating is skipped.

### Revision 580

> Implemented a fix for Art of Fighting, MFIFO was clearing our counted size when
> it shouldn't have been.

### Revision 581

> Restructured the build system from the ground up.  3rdparty libs have been moved
> back into a /3rdparty folder, and are compiled as libraries.  Most relevant
> plugins are part of the pcsx2_suite_2008.sln.  Revision tagging of filenames is
> still there, but is now disabled by default.  Pathnames with spaces shouldn't
> break the buildscripts anymore.  Removed tons and tons of files in an effort to
> simplify the repository and build system management.  So if a solution file
> you're used to using is missing, it's missing for a good reason (means the
> project can be built either from the Suite solution, or by double-clicking the
> project file from explorer, from which MSVC creates a new solution for you).
> 
> I'll put up a wiki soon which covers new compilation features and stuff, like
> how to re-enable revision tagging, and how you can direct compiled exe/dlls to
> be copied to any destination of your choice (yay!) -- plus many other compiling
> tips (if I can remember them all! &gt;_&lt;)

### Revision 582

> Added a compile guide to the wiki.

### Revision 583

> Fixed some small errors in the new solution file settings, and added gnu_gettext
> to bin, since it's a dll dependency of Pcsx2.

### Revision 584

> Edited wiki page through web user interface.

### Revision 585

> Fixed image links in the new CompileGuide wiki page.

### Revision 586

> Forgot a set of quotes.  Build system should be able to cope with spaces in
> project folders now.

### Revision 587

> Wiki: Added note about logging out to have environment var settings take effect.

### Revision 589

> Oops, hit OK instead of cancel on my last commit.  Here's the second part I
> missed.
> 
> Removed Commandline dialog from Release builds (it's meant for giving debug-
> style commands to homebrew diagnostic ELFs used for testing Pcsx2/Ps2
> compatibility). Removed the compatibility list, which was just a local copy of
> the online resource.  Replaced it with a link to Pcsx2 website. :)

### Revision 590

> Linux: Get the main program compiling again. I'll work on the plugins later.

### Revision 591

> Now calmping code added in r579 is enabled only in &quot;extra&quot; setting or above,
> because it slows down some games
> 
> WinGUI: Disabled arguments menu in release build, for sure :p
> Buildsystem: Made pcsx2 dependent on zlib, and changed post-build script a bit

### Revision 592

> Revert a cdvd timing change from playground. Fixes some games that depend on
> longer seek times.
> Also removed one more console log from release builds.

### Revision 593

> Added some better support for 8 bit VIFdma writes, cleaned up some logging
> stuff, and added version resources to SPU2-X and ZeroSPU2.

### Revision 595

> New Feature: Press TAB to toggle the framelimiter on/off (as a substitute for
> hitting F4 several times).  Usable as a &quot;turbo&quot; feature, similar to other emus.
> 
> Many minor code cleanups to logging and constants.

### Revision 596

> Applied SUPERVU_VIBRANCHDELAY fix to IBGEZ/IBGTZ/IBLEZ/IBLTZ opcodes. ICO SPS
> will be gone without gamefix now :)
> 
> WinGUI: Added SSSE3 detection message into a CPU config dialog.

### Revision 597

> Linux: Get most of the plugins to build. ZeroSPU2 is being stubborn...

### Revision 598

> Ico gamefix not needed anymore.
> (It's still there for Linux, I better don't touch that :p )

### Revision 599

> More work on patches removals and cleanups

### Revision 600

> Fixed bugs in LDL/LDR instructions; fixing various TLB Miss errors in assorted
> games (namely ones that worked in the old VM builds). The instructions were not
> sign-extending values into the upper 32 bits of the target register. (LDR in
> particular has odd rules for sign extension)
> 
> Some minor cleanups / correctness fixes to the IPU's register Read/Write
> functions.
> 

**[jdastri...](https://code.google.com/u/106159830304008086195/)**
> 
> Am pondering whether this could be responsible for the &quot;Auron: Look!&quot; bug in FFX, testing now.
> 

**[jdastri...](https://code.google.com/u/106159830304008086195/)**
> 
> Hmm nope, didn't fix it, however, there is a new message now:
> &quot;vtlbDefaultPhyWrite32: 0x213CA90&quot;
> 
> Using European BIOS (not sure of version, but the hardware is the latest version of PS2), r613 of PCSX2, running from an ISO of the game.
> 
> QQ.

### Revision 601

> Completely botched my last commit.  Left the IPU's cleanup only half finished.
> &gt;_&lt;

### Revision 602

> Fixed a foopah in the LWL fix from earlier. &gt;_&lt;

### Revision 603

> Damnit.  LWR() is a pita.

### Revision 604

> Modified the GIF and SPR in my wierd backward dma way :P should resolve problems
> with the Avatar games, 24 videos and hopefully anything else which has broken
> due to recent changes.

### Revision 605

> Small fix for a regression i caused in r604 with Ridge Racer V, also fixed a bug
> in MAXbc on the VUrecs and added an optimization for MINIbc
> 

**[voidsen...](https://code.google.com/u/107070912382650347215/)**
> 
> somewhere between r595 and r605 the FMVs are broken, showing a bunch of green squares
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> That was caused by this revision.  It was fixed by a reversion in 607/608.

### Revision 606

> Merged all recent bugfixes and stable changes into RC branch.  (RC branch still
> uses the old buildsystem)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Btw, my apologies.  It's my fault for killing all comments in our repository.  I was fiddling with some features in Subversion for changing commit logs and stuff, and apparently they cause Googlecode to erase all code comments. -_-
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Omg, you gotta tell me how you did that :D
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> You can change commit log easily in Windows with TortoiseSVN.
> I wonder how we can continue programming without any comment :)

### Revision 607

> Merged Ref's latest bugfix/opt into RC, after he and cotton finished debating
> it's validity.  (for score keepers: Ref won this one! ;)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> hahah thanks ;p  just dont wipe the comments again, or ill have no ammo!
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> lol

### Revision 608

> ... see above.

### Revision 609

> RC: Reverted SPR &quot;fix&quot; from r506 for now, since it turned many game FMVs into
> green screens, followed by hard locks. &gt;_&lt;
> 

**[andreabo...](https://code.google.com/u/104155387423468329075/)**
> 
> i  think is r605!
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> wtf... the videos looked fine here, plus now the game will hard lock and crash, which i think is worse than the video hard locking after a bit :p
> 
> but what games had green blocks and hard locking? none showed here (Ridge racer videos have always had green blocks afaik, not just this change)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> fixed now... lol

### Revision 610

> RC: Some important changes didn't get merged right, thanks to TSVN glitches. -_-
> (it's been a long night)

### Revision 611

> SPU2-X: Another sync regression fix.  My earlier experiments didn't fly, so I
> reverted the TimeUpdate call in spu2_read also (negative impact on some dma-
> related things, but fixes lots of other weird stuff).
> 
> Changed several instances of afxres.rc in plugins to be afxresmw.rc (for VS
> Express)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Thanks for putting the inline assembly in in both Microsoft &amp; GCC form; one less spot to change when working on the port... :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> It's just copied straight out of pcsx2, yea. ;)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh, it was, wasn't it?
> 
> I've passed by it a number of times; not sure why I didn't recognise it.
> 
> Still fighting with SoundTouch and ZeroSPU2; passing ../../ in the location for SoundTouch seems like it's screwing with when SoundTouch tries to find the configure.ac file, which is back in the ZeroSPU2 directory...
> 

**[guessous...](https://code.google.com/u/101016105528989795743/)**
> 
> hi Jack,
> thanks for finally putting the mixer.cpp fix , for cubic.
> However I don't know if you noticed that in  issue 65 ,
> i.e https://code.google.com/p/pcsx2/issues/detail?id=65
> I've put additional comments.
> Especially I persist to say that doing s32 mu = vc.SPc
> is more accurate than s32 mu = vc.SP + 4096 when exiting loop.
> Also I'm wondering if it's not worth to clip negative vals from
> cubic interpolation.  Anyway if this bother you, I won't insist more, promised !

### Revision 612

> Fix for my earlier mistake causing green blocks on videos, remind me its never
> good to alter memory that you arent suppose to alter ^_^

### Revision 613

> RC: Merged unbroken SPR fix, and set the version number back. ;)
> 

**[stav...](https://code.google.com/u/108927539879842369222/)**
> 
> First of all, I'd like to say that some of the latest changes (can't
> really say which revision exactly) affect  Issue 46  to a certain degree,
> something in the latest builds helps cure some of the issues Animaniacs:
> The Great Edgar Hunt had with graphics, black and colored polygons no
> longer flicker like mad and the textures don't flicker colors either.
> Black and while polys do appear and flicker as you play, which looks like something SPSish as far as I can tell (or something of that kind at least), but a good deal of issues are gone by now.
> 
> And second, I just wanted to express my amazement at what you guys are
> able to do. Being a coder myself, I have to admit that such level of
> coding as PCSX2 demonstrates and such level of understanding both
> hardware and software is way behind what I can possibly imagine.
> PCSX2 is simply an incredible and unique piece of software - absolutely
> astonishing. Keep up the wonderful work, guys! :)

### Revision 614

> Tagged SPU2-X v1.1 release.
> 

**[jdastri...](https://code.google.com/u/106159830304008086195/)**
> 
> quick changes to let ICC compile (note: also turn on /QxSSSE3 instead of /archSSE2 for a 9% speed increase on SSSE3 based PCs)
> 
> 
> 
> 
> 
> 2 line-by-line comments
> 
> 
> 
> 
> /trunk/plugins/GSdx/stdafx.h &nbsp;
> r463 &nbsp;
> line 60:
> 
> 60: #ifndef RESTRICT
> 
> nuke the #ifdef case for ICC, it doesn't use RESTRICT
> 
> 
> 
> /trunk/plugins/GSdx/xbyak/xbyak_util.h &nbsp;
> r469 &nbsp;
> line 10:
> 
> 10: 	#if (_MSC_VER &lt; 1400) &amp;&amp; defined(XBYAK32)
> 
> ICC should also take this path, since intrin.h is an MSVC thing and will break compile for ICC.
> suggested to change to:
> #if ((_MSC_VER &lt; 1400) &amp;&amp; defined(XBYAK32)) || defined(__INTEL_COMPILER)
> 

**[jdastri...](https://code.google.com/u/106159830304008086195/)**
> 
> How the hell those last 2 comments got there I have no idea, sorry : |
> 

**[kva...](https://code.google.com/u/111338807904229792929/)**
> 
> If You have error after posting, so don't refresh or don't go back. Just close google code and run it again, Your post will be here. This is google code bug i think.
> 

**[jdastri...](https://code.google.com/u/106159830304008086195/)**
> 
> My error is that it posted in the complete wrong place (meant to be in issues .. some how it ended here?)
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> strange, but we had a slight screwup with the code comments earlier.
> Could be related :p

### Revision 615

> ZeroGS: Resolve  issue 71 .

### Revision 616

> Linux: Get ZeroSPU2 compiling. May be modified later, because I'm not sure I'm
> happy about manually copying libSoundTouch.a in build.sh.

### Revision 617

> Linux: Missed a plugin or two. Now it should compile.

### Revision 618

> Fixed a bug in the savestate system that caused memcards to eject when they
> shouldn't have (had uint instead of u64 &gt;_&lt;).
> 
> Developers: Changed the way PCSX2_ALIGNED16 macros work, so that they're more
> friendly to MSVC and Visual Assist X intellisense (more more red squigglies on
> vars like cpuRegs!)

### Revision 619

> SPU2-X: Trying a new (experimental) DMA option which may fix problems in DMC1,
> but might break more than it fixes?  (we'll find out!)
> 
> Also - Added some options to DSound driver.  Enabling Hardware mode on dsound
> might improve dsound compat on some soundcard drivers, for those who can't use
> XA2 or have problems with XA2 stability.
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Going to try thanks.
> Did you based this on the line code I added on  issue 18 ?
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Just tried it and the devil may cry problem is still there.
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Oh I think I think where the error is, You add my line of code at the wrong place. (mostly my fault the code I copied is there 2 time)
> The code should be put at Line 321
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Sorry for comment spam. I mean line 302
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Well.. i just tryed your new code with the line I added to the earlier code, And My line doesn't seem to fix devil may cry anymore. with this new dma stuff.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Hmm, yeah I should set it up so both of those share some of that code, actually.  I think I can, anyway.   Or maybe it'd be more trouble than it's worth.
> 
> As it turns out I only modified the DMA Reads (which aren't used very often by most games).  Dunno if it would actually affect DMC or not.  Could be your problem is random.  I mean it sure seems random.  The DMC Issue has been a series of &quot;it works!&quot; and &quot;it's broke!&quot; for like months from various uses, and I really don't see how any of this stuff could affect it in any significant way.
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Well I With my modification (file in  issue 18 ) I have tryed it ferry often to not let this be luck. ANd it was really working great.
> I havent seen anything bad related to other games.
> SO you may consider reverting the dma.cpp and put my linee of code and wait for feedback from others.

### Revision 620

> Plugins: Add a check for libjpeg-dev to ZeroGS( Issue 60 ), and a few minor
> tweaks.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Delete configure file -- it's automatically generated from .ac
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Sure, sometime in the next batch of commits.
> 
> Didn't even notice it was in svn. looking at the history, looks like it's been there for a long time, too...
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> And ine thing -- why we have commented cg checks?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Not sure; looks like it's been commented since at least pcsx2 0.9.4....

### Revision 621

> Quick tweaks to the Compile Guide to make it a little more clear regarding svn
> revision tags.

### Revision 622

> ZeroSPU2: Change the ini file to be more easily editable by hand in Linux, and
> assorted cleanup.

### Revision 623

> RC: SIO's memcard ejection fix from trunk.

### Revision 624

> Remove forceinlining on a few functions that won't inline, a few minor tweaks,
> and add a warning in the build file for Linux x64 people trying to compile.

### Revision 625

> Linux: Remove the ICO Gamefix, since refraction took it out on Windows.

### Revision 626

> Linuz CDVD Iso: Fix a major Linux bug that was preventing certain titles from
> loading in this plugin. Dark Cloud 2, Atelier Iris 3, and Xenosaga I for
> example. No more switching back and forth between Linuz and EFP. :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Finally tracked the bloody thing down. Surprised it wasn't causing issues in Windows as well, if it was checking if an unsigned variable is -1. :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh, did find one game that still needs EFP. This is a big improvement, though...
> 

**[silicon...](https://code.google.com/u/106377873407375563112/)**
> 
> Kudos for the fix accum. That plugin prevented me from running my svn compiles until I found out about it in an older post of yours.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Thanks. This bug has been a long standing pet peeve of mine; in fact, it was one of my bigger reservations about dropping 64 bit support, becase it only existed in 32 bit Linux...

### Revision 627

> Minor Optimization: Added Const support to Vtlb's Load and Store
> implementations.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> It's actually a significant amount of code, but the speed gain seems insignificant to me.  In cases where const prop is available, the vtlb instruction overhead is reduced by 2-3 (10-12 less bytes of code generated).  So it should certainly be faster, but might only really be noticable on AMDs, P4s, and older Cores.
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> I don't know why, but after this change the videos of Persona 3 FES that was sounding crackling until now (even if they got 60 FPS and lots of CPU power free), now sound a lot better (still not perfect though :D)
> 
> Anyway yes, i've noticed a little improvement in speed. :D
> 

**[tiku...](https://code.google.com/u/112341931358559328015/)**
> 
> Huh? I see all Persona 3 FES videos correctly, unless i use a 2x (or more) at EE sync hack.
> 
> With default or 1.5 they're running great, at least for me.
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Yes tiku is right. Some game's FMVs tend to crackle if you're using cycles higher than 1.5. Anyway I approve this change, any optimization is welcome, thanks Jake.
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> @fea:
> even if you are under fullspeed you will have only 60-70 CPU usage.
> Thats due to MTGS.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Few percent on suikoden5 here. Anything helps I guess ;)

### Revision 628

> IOP Fixes/Optimizations:
> * Fixed the IOP's recExecute so that it correctly preserves X86 registers (EDI
> and EBX were not preserved!)
> * Optimized the recExecute procedure, seems like a nice speedup in FMVs and
> some games that are IOP intensive.
> * Renamed psxMemRead to iopMemRead, added new Virt/Phys functions, and fixed
> several instances of DMAs using translated addresses (DMAs are always physical
> maps).  Our IOP doesn't really emulate the tlb so it won't fix anything, but
> it's more correct in cas stuff is better supported in the future.
> * Removed unneeded FreezeMMXRegs, since the IOPrec doesn't use any mmx/xmm regs
> anyway.
> 

**[Xeli...](https://code.google.com/u/111226943598339957997/)**
> 
> What are some IOP intensive games?
> 

**[silicon...](https://code.google.com/u/106377873407375563112/)**
> 
> You forgot the &quot;%&quot; signs in front of the registers in pcsx2/x86/aR3000A.S
> line 179 and 180. Breaks the build on the gcc platforms. they should read:
> 
> pop %ecx
> pop %edx
> 
> Also in pcsx2/Linux/DebugDlg.cpp there are four occurrencies of PSXM still
> left (line 249, 253, 321, 326):
> 
> mem = (u32*)PSXM(addrf);
> 
> could you change them to read:
> 
> mem = (u32*)iopMemRead32(addrf);
> 
> Those changes are all is needed to be back on track on the other
> platforms, so please apply them since you have svn access.. thanks a lot ;)
> 
> I'd send a patch in the GNU patch format but I don't know whether they're usable on ms products.
> 
> Cheers.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> They are useable in Windows with Tortoise SVN, which the whole team (or majority) uses.
> 
> Or, of course, I'm the Linux person on the team, so I'd be able to use this.
> 
> This update is a pretty typical issue, though. Any time a *.S file is updated, it's pretty likely that the %'s get left out unless I'm the one doing it... :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh, and I'll change the lines in DebubDlg.cpp, but it's essentially dead code at the moment; it broke, and was already in bad shape when it broke, and I haven't spent the time to fix it yet.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> &gt;&gt; This update is a pretty typical issue, though. Any time a *.S file is updated, it's pretty likely that the %'s get left out unless I'm the one doing it... :)
> 
> ... because %'s are EVIL. X(
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Certainly explains why I'm the one always committing them. :)

### Revision 629

> Linux: Quick fix for the last revision.
> 

**[silicon...](https://code.google.com/u/106377873407375563112/)**
> 
> thanks arcum... I guess u got enough sleep time :P
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yep. And it was the same type of issue I see over and over again...

### Revision 630

> LilyPad: Minor dialog updates.  Display FF axis names, display version in config
> screen.

### Revision 631

> Fix a segfault issue in ConvertTo16 on ZeroGS, and make a few changes in spu2-x
> for later use.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And yes, I'll change that copyright notice later.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> yay, yeah I'll help work on some of that stuff in spu2-x soon.  I needed to take an spu2 break tho. :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Cool.
> 
> It still doesn't even compile as a null plugin, but figured I'd throw in what I had so far. I still am going to need to remove __forceinline on a few functions that gcc says aren't inlinable, and change a few u32's in Spu2.h to ints.
> 
> The Linux folder is still basically a jumbled mess. Adding the dialog won't be an issue; I was just waiting till it works as a null plugins till I did it.
> 
> One of the bits that would probably be the most helpful on it would be if you took the contents of the Alsa.cpp file, and changed them to be set up as a module in spu2-x...
> 
> I can understand needing to take a break, though. I cycle through different project a lot due to that...

### Revision 632

> MMI: Fixed a minor issue in PSUBUB/PSUBUH, and implemented recompiled opcodes
> for PMTHL/PSUBUW.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> ungigned 32-bit comparison? :)
> 

**[tmkkmac](https://code.google.com/u/tmkkmac/)**
> 
> @arcum42
> lol, typo :p
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> cool, more opcodes :D
> are there any intensive opcodes left wich aren't yet recompiled?
> 

**[tmkkmac](https://code.google.com/u/tmkkmac/)**
> 
> @nexxus86
> Still there are a few in MMI, but genereally MMI opcodes are not intensive.
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> i mean in general an not MMI only.
> 

**[tmkkmac](https://code.google.com/u/tmkkmac/)**
> 
> All VU instructions, and almost all EE instructions are already recompiled. So this kind of opcode level optimization will not improve performance drastically, until AVX appears.
> 

**[shagkon](https://code.google.com/u/shagkon@gmail.com/)**
> 
> What is AVX?
> 

**[rbuldo](https://code.google.com/u/rbuldo@gmail.com/)**
> 
> http://en.wikipedia.org/wiki/Advanced_Vector_Extensions
> 

**[s2d4thew...](https://code.google.com/u/100807966303897968669/)**
> 
> Will this emu still be developed in 2011? :P
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Probably. There are still PS1 emulators being worked on up to this day.

### Revision 633

> Bring in the ICC patch that makes pcsx2 build on that compiler.
> Thanks to fea for this one ;)
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> Now we need only to fix some little details on the various plugins (GSDX crash on ESC and linking error on SPU2-X and Lilypad), to make everything working.
> I'll work on it as soon as i can. :)
> 

**[jdastri...](https://code.google.com/u/106159830304008086195/)**
> 
> What 'linking error'?
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> SPU2-X and Lilypad makes link error on the .def file saying that there are some unresolved external. (on SPU2-X is s2r_replay, i've made a tentative patch on the issue, go and take a look, but i'm still not entirely sure it's the right way to fix this.)
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> I've completed the fix for SPU2-X. It is ready on the issue tracker, now i'll work on lilypad even though i think its basically the same problem. :)
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> Maked the patch for Lilypad too, i've posted it in the  issue80  on the tracker. (with this the basic plugins compile perfectly with ICC)
> 
> Now i'm wrestling with the last plugin that doesn't want to compile. :D
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> Great work!
> it let me re download the ICC compiler and re install it....
> 

**[jdastri...](https://code.google.com/u/106159830304008086195/)**
> 
> @fea: Oh yea, forgot about that one. I ended up just cutting the replay out of the ICC build.
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> When the dev team will review these 2 patches for SPU2-X and LilyPad and commit them we'll have a complete build set for ICC. :D
> I'm now working fixing the minor plugin to build (the various NULL and such)
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> I test FF12, fatal fram1. It seems the ICC build and VC build have not any difference of the performance, though the ICC build size is almostly 2 times of the VC build. Maybe the critical part is GSDX.
> 

**[jdastri...](https://code.google.com/u/106159830304008086195/)**
> 
> When profiling the binary, it seems that most of the processing time is spent in the CPUs (EE / VU), so obviously this will mean that those prove the highest performance gain.
> 
> In saying that, you also have to realize that this is going to be optimized for INTEL processors, not AMD. If you compiled it yourself, remember to also compile the main PCSX2 Binary with SSSE3 optimizations, too.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> my cpu is E5200，enabled all possiable optimization, include SSSE3 output. But my video card is N6600 and is the bottleneck. I ever oc my cpu to 3.0Ghz (defualt is 2.5G), and in FF12 the fps no change, so I feel the GSDX is the critical plugin.
> 

**[jdastri...](https://code.google.com/u/106159830304008086195/)**
> 
> Well, as GS emulation is largely to do with graphics, you couldn't hhave honestly expected an increase just by having (compiler-generated) code optimization anyway ; )
> 
> Although FF12 isn't really very graphics intensive is it? I've always seen it at max FPS and my system isn't really high end.
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> It depend HIGHLY on the game, on persona 3 i gained 1-7 FPS depending on the scene...(i have a Core Duo T7250 2 Ghz), on some other no gain. ;)

### Revision 634

> Yay more header file cleanup chores!  Removed most of the Windows.h dependencies
> from non-Win32 specific files, and fixed the annoying ARRAYSIZE warnings.  Let's
> say it together: &quot;We all should love C's archaic include system, because it
> makes Jake and Arcum work really hard for no good reason.&quot;
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> C++ and x86 asm are the two languages i program with, and i gotta agree with you, i cannot believe we'r in the 21st century and changes haven't been proposed to replace the include system with something more optimizied, in fact some compilers do the include job for you if they are smart enough. Check Codeblocks.
> 

**[silicon...](https://code.google.com/u/106377873407375563112/)**
> 
> In /trunk/pcsx2/x86/ix86-32/iR5900-32.cpp from line 148:
> 
> ssprintf( filename, &quot;dumps\\R5900dump%.8X.txt&quot;, startpc );
> 
> That's not a valid path for the non-windows platforms, I guess  you should keep if the #ifdef _WIN32_ and use the &quot;\&quot; &quot;/&quot; path separators accordingly.
> 
> Cheers.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Actually I have nice functions to fix that, which are #ifdef free.  I just got lazy because it's ugly dumps with no labels and I couldn't care less if they never work anyway &gt;_&lt;
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> So you change ARRAYSIZE to ArraySize? ZeroGS OGL should be fixing too.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Hmmm... Fixed the ARRAYSIZE warnings as in broke the plugin API? So we can start going through and making all the API changes that have been on our wishlists for a while now?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh, and don't worry, anyone who uses Linux. I'll have this working in Linux again shortly...

### Revision 635

> Clean up Jakes commit in r634, and get rid of some dead code in the assembly
> files.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And, yes, I realise I left it building in debug mode. I'll worry about that later.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yeah I forgot to mention that I axed the PerfCounter code.  Using rdtsc and/or QueryPerformanceCounter is almost never a good idea for profiling code.  It's just too unreliable.
> 
> The SamplProf.cpp for Win32 is better (does the same basic thing as like VTune and such, but on a much simpler level).  Dunno if a linux equivalent could be made.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Probably. There's some profiling code in the opengl version of ZeroGL for Linux, though I'm not sure if it works.
> 
> Since I was in there, figured I'd axe the old x64 bit assembly, too.
> 
> Looking at the assembly, I really wish that __delspec(naked) functions wouldn't mix C and assembly, or at least would keep all the C limited to function calls, because that would make maintaining seperate assembly files a lot easier... (I was just looking at the PITA that aR3000A.S is. I'm still not convinced that it's implemented correctly...)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Well the ARRAYSIZE thing was just a problem I've had for a long time now.  I actually added it to PS2Etypes myself, as I recall, trying to fix the Windows.h conflicts before.  But no matter what I did I'd either get warnings or errors.  So finally I decided to rename it completely. &gt;_&lt;
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> &gt;&gt; Looking at the assembly, I really wish that __delspec(naked) functions wouldn't mix C and assembly, or at least would keep all the C limited to function calls.
> 
> Yeah, not really possible, without really hurting performance. :(  I tried some various things but I'd loose 5-10% speed usually.  DispatcherReg is absolutely critical to performance of the emulator.  I'd recode it as all asm but, as you pointed out, the one in R3000a.S is a mess, and the MSVC one would basically look the same, and then I'd have no idea if I did it right or not. ;)
> 
> But right now I'm getting errors on std::min/max -- the ones I removed and you re-added.  I dunno why those are getting errors.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Hmmm...
> 
> I readded them because without the std:: part, they were coming up as undefined.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> How about if you add using namespace std; to those files, and remove the std:: again? That'd work on the Linux side...
> 
> And it's a pity. I was hoping it'd be practical to, say, move:
> s_pDispatchBlock = PSX_GETBLOCK( psxRegs.pc );
> 
> if( s_pDispatchBlock-&gt;startpc != psxRegs.pc )
> psxRecRecompile(psxRegs.pc);
> 
> into a separate function...
> 

**[saku...](https://code.google.com/u/103038722609933226153/)**
> 
> R635 doesn't compile with vs2008
> &quot;std::&quot; error
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yes, that's what me and Jake were just talking about. Removing them in r634 broke gcc, and adding them back in broke Visual C++.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I had a left-over windows.h I didn't remove.  It was mucking with the min/max defines. &gt;_&lt;  I'm fixing it now, along with finishing up some things I didn't do before.
> 
> &gt;&gt; And it's a pity. I was hoping it'd be practical to, say, move [...] into a separate function.
> 
> Yea, it'd simplify the asm a lot, but the overhead of invoking a function and returning from the function would be that 5-10% performance hit I mentioned before.
> 
> On the other hand, if drk||Razi writes/finishes his new block manager, it'd mean that the whole PC_GETBLOCK macro mess would go bye-bye and be replaced with a much simpler design.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That'll be nice.
> 
> And I hate it when an extra include mucks things up.
> 
> Still looking at .S files. Interesting to see a file dedicated to a Linux version of memcpy_mmx, and then realize that it's only used once in the program, and that use is only done on Windows for some reason...

### Revision 636

> Re-re-fixed the Windows.h mess.  PsxCommon.h still had a win32 include, and
> cdvd.cpp and misc.cpp had some win/linux code which I relocated.  Also, cleaned
> up the vtlb's SysExceptionHandler stuff -- moved the platform-specific portions
> to WinSysExec and LnxSysExec, and moved the shared code portion to a new
> function in Memory.cpp.
> 
> (Yes, Linux is probably broken again.)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Oops, forgot the other part I was working on when the std::min/max thing came up: I made some of the functions in the Path namespace API to be a bit more user friendly. :)  They're not as &quot;efficient&quot; now, but eh, it's all gui stuff.  Friendly code is more important I figure.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> If you added a file without adding it's name into the list in Makefile.am, yeah, it is.
> 
> Not an issue, though. I'll merge the minor cleanup I was doing with fixing this. (I'm adding a header with most of the extern &quot;C&quot;'s for the assmebly files in it, so they aren't scattered all over the place...)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Never mind, you did add it. :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> https://code.google.com/p/pcsx2/source/browse/trunk/pcsx2/Linux/Makefile.am?spec=svn636&amp;r=636
> 
> I added it :)
> ... but I'm sure I broke something else anyway :p
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> hi,jake
> can you add a ICC optimization configuration on the wiki page
> after the windows and linux both work ok :p
> thanks your and arcum42's hard work
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Eh, we'll see. I have to get my code changes working properly before I update and fix anything that needs fixing.
> 
> Guess I'll fix up memcmp_mmx afterwards. Looks like it needs extern &quot;C&quot;s for FreezeMMXRegs...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh, I can do that. I just put it on hold for a few minutes while I checked to see what broke in this commit. Right now Linux isn't using memcmp_mmx at all, but the reason it isn't is obsolete. That's why I was looking at it...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Incidentally, the only thing preventing this commit from compiling on Linux was the capitalization of &quot;cdvd.h&quot;. :)

### Revision 637

> microVU rec stuff

### Revision 638

> Fix Linux. Move most of the externs for functions in .S files in Linux to one
> header, and reenable using memcmp_mmx in Linux.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Think I accidentally reverted a minor change to SuperVUInitLiveness.
> 
> Easily fixed, though, and it's not something that'll really cause problems.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Looks like I need to make a few minor adjustments. Another commit will be on it's way shortly...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Actually, looks like something else broke Linux, though it compiles. Time to play with it a bit...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I may have very well screwed something up in my commit.
> In what way is it broken?  Ie, does it crash, and where/how?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Running any cd gives:
> ...
> # Initialize Start.
> # Initialize GS ...
> # Initialize INTC ...
> # Initialize TIMER ...
> # Initialize DMAC ...
> # Initialize VU1 ...
> # Initialize VIF1 ...
> # Initialize GIF ...
> # Initialize VU0 ...
> # Initialize VIF0 ...
> # Initialize IPU ...
> # Initialize FPU ...
> # Initialize User Memory ...
> # Initialize Scratch Pad ...
> # Initialize Done.
> EE DECI2 Manager version 0.06 Feb  6 2003 08:38:48
> CPUID=2e20, BoardID=0, ROMGEN=2003-0325, 32M
> loadcore RegisterLibraryEntries (1944c):   sifcmd
> intrman RegisterIntrHandler (19478): intr INT_dmaSIF1, handler 183c0
> Protected memory cleanup. Offset 0x10c0
> Protected memory cleanup. Offset 0x10c0
> Protected memory cleanup. Offset 0x10c0
> Protected memory cleanup. Offset 0x10c0
> Protected memory cleanup. Offset 0x10c0
> Protected memory cleanup. Offset 0x10c0
> ...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Ok, yeah I broke the Exception Handler.  It's probably not masking the pagesize correctly.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yp, that's what I did, but not to the pagesize.  I actually got pageoffset and pagesize kind of confused.  I'll commit the fix momentarily.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh, yeah, I think I see it:
> SysMemProtect( ptr, 1, Protect_ReadOnly );
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> The debug build's broken, too, but that's easy to fix. a .cstr() was left out of iR3000A.cpp on line 197...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Nah, SysMemProtect on the Linux side automatically transforms the 1 into a 4096 now, so that the code for Win32 and Linux can be the same in Memory.cpp.  What I forgot to do was align the pageoffset also.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Ah. Hadn't looked at it that closely yet.
> 
> In any case, I'm building it now, so we'll see.
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> This break the ICC build of PCSX2, i'm working on a patch and i'll post it here as soon as I can. :)
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> Posted on the last comment of the  issue69  . Review it and post it on the svn.

### Revision 639

> Enabled PCH for w32pthreads library.  It compiles a *lot* faster now. ;)  [whole
> thing rebuilds in under a second on my machine, heh]

### Revision 640

> Linux: Fix the SysPageFaultExceptionFilter so that it aligns to the pagesize.

### Revision 641

> Ah fudge. -_-
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That did it. Back to normal...

### Revision 642

> 90% of an implementation of memcpy_fast_ for Linux. And fix debug mode.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> The copy of memcpy_fast_ in this commit is broken, but is most of the way there, so I wanted to commit it before anything happened.
> 
> I've already fixed the conversion mistake I made, but when I commit it, I'm going to temporarily make it optional, till I know how reliable it is.
> 
> StarOcean gives different errors with it on, which I find interesting...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And now I can't reproduce that. Weird. Oh well, it'll probably be a short test period.

### Revision 643

> Finish the Linux implementation of memcpy_fast_. I've disabled it by default
> until I'm sure it's working right, but it can easily be enabled in build.sh.
> Should be a speed boost in Linux (which Windows already had), but I haven't
> tested it enough to be able to tell yet.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And, in fact, even thought it started up properly a minute ago, now it's not working again.
> 
> Irritating...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh well, I know the fix was right. I probably overlooked something minor.

### Revision 644

> Win32: One more foopah left over from r634 needed fixing, this one caused games
> running at very high FPS to &quot;freeze&quot; for 2 second intervals at a time.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Heh. Brought the multiplier in from Linux, I take it?
> 
> Oh well, it happens...

### Revision 645

> Get the Linux side of things ready for when cotton's done with microVU. I'm sure
> I'll have to make significant changes at that point, but it's good to have the
> framework in place...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I was probably overparanoid with the #ifdef's, but I didn't want to mess up anything cottonvibes was working on.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Think I'll wait on anything else on this till microVU's actually done, though.
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> i'm doing major emitter changes now, so i wanted to backup my microVU work.
> 
> so its best to not port it to linux at this time since the current code is broken and WILL change.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> No problem; I just mainly wanted the structure to be there, and to actually have the assembly file ready, even if the contents were going to majorly change.
> 
> And I'd already decided to comment out my changes to configure.ac next commit; I just haven't gotten to my next commit yet...

### Revision 646

> A few minor changes.
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> Intel build fixed. :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yep. Don't expect me to remember what breaks ICC, though. It's hard enough trying to keep track of what breaks gcc and Visual C++ at the same time. :(
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> Don't worry, i'll remember and make patch for you whenever it happen. :D

### Revision 647

> major pcsx2 emitter change.
> the emitter is now 'templified' so that you can run multiple instances such as:
> eMOVRtoR&lt;0&gt;(EAX, ESP);
> this uses emitter instance #0
> to use another instance you can simply change the number in the brackets like:
> eMOVRtoR&lt;1&gt;(EAX, ESP);
> will use instance #1.
> 
> all old-functions are mapped to instance #0 by macros.
> like:
> #define MOVRtoR eMOVRtoR&lt;0&gt;
> 
> 
> why do this to the emitter?
> so we can have thread safety, and eventually thread the recompilers using
> different emitter instances.
> 
> 
> note: this took me forever to get working (around 12 hours of non-stop coding).
> however for some reason debug build is being extra-picky and still giving
> compile errors.
> hopefully Jake or someone else can fix this, because i tried a few stuff, and
> just got more compile errors &gt;&lt;
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> I think you forgot the ix86_macros.h file...
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> yeah i did, sorry :P
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> And you brocken Linux build too
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> All right, here are the issues I'm running into so for:
> First, none of the functions in ix86.inl are in headers. And they need to be in headers, because some of them are calling functions that are implemented later in the file.
> 
> And a few of them are calling functions that aren't implemented at all. I'm assuming eeNOP is a typo for eNOP, but I'm not seeing eLEA32RStoRI anywhere.
> 
> Incidentally, there were the ones I ended up adding to ix86.h, becides uncommenting the ones that were already there:
> emitterT void eMOV32RtoR( x86IntRegType to, x86IntRegType from );
> emitterT u32* eJMP32( uptr to );
> emitterT u8* eJMP8( u8 to );
> emitterT void eCALL32( u32 to );
> emitterT void eLEA32RtoR(x86IntRegType to, x86IntRegType from, u32 offset);
> emitterT void eLEA32RStoR(x86IntRegType to, x86IntRegType from, u32 scale);
> emitterT void eNOP( void );
> emitterT void eAND32I8toR( x86IntRegType to, u8 from );
> emitterT void eAND32ItoM( uptr to, u32 from );
> emitterT void eLEA32RRtoR(x86IntRegType to, x86IntRegType from0, x86IntRegType from1);
> emitterT void eAND32I8toM( uptr to, u8 from );
> emitterT void eLEA32RStoR(x86IntRegType to, x86IntRegType from, u32 scale);
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> You know, I just realised: eLEA32RStoRI should actually just be I. Must be an accidental paste. Never mind...

### Revision 648

> these files aren't needed anymore

### Revision 649

> accidentally deleted this file and didn't include some other file &gt;&lt;

### Revision 650

> minor VU fix thanks to nneeve

### Revision 651

> MMI: Added recompiled version of PPAC5/PEXT5, and optimized PADDUW a bit.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Another instructions is great always like such sort of commits

### Revision 652

> Added the second part of emitter macro functionality, by making the emitter
> instance configurable.  We can't actually use it yet tho, since everything
> shares iCore, and thus everything needs to share the same emitter instance (for
> now!).
> 
> Fixed new emitter so it compiles in Debug builds, cleaned up the header files a
> bit.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Linux build is still brocken. How could ModRM&lt;I&gt;(something) be compilable?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Believe me, it is. Linux commit coming out shortly.

### Revision 653

> Fix a few typos, as well as Linux.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> The .inl files shouldn't be compiled as source files.  They're actually include files only.  So you should be able to remove them completely from the source list and add them as include dependencies instead. :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> This worked, and I didn't see much info on using gcc with include files.
> 
> I like having all the files listed there anyways, and it doesn't really hurt; you'll notice I've got headers in the makefile, too...

### Revision 654

> Committing the beginnings of a new PS2 Exception Handler!  This is very much a
> work in progress, but it shouldn't really break (or fix) anything in its current
> state.
> 
> EE Interpreters: Fixed some signed/unsigned mistakes in some instructions,
> namely DIVU, DIVU1, unsigned Traps, and a couple unsigned right shifts.  (all of
> these were already emulated correctly in the recs)
> 
> Also: Removed the ThreadPriority stuff from Pcsx2, since it was a throwback to
> the days of Win95's unstable multitasker. If you really really feel like you
> need to change the thread priority of Pcsx2, use the Windows Task Manager or a
> third party util.
> 

**[Xeli...](https://code.google.com/u/111226943598339957997/)**
> 
> What improvements will this new exception handler bring with it?
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I honestly haven't got a clue, but it's fun to code! :D
> 

**[gamersat...](https://code.google.com/u/117184583080456252413/)**
> 
> Uggh more ini changes. Just what I need.(Keep up the goodwork :))
> 

**[jdastri...](https://code.google.com/u/106159830304008086195/)**
> 
> Hopefully it should help use easier diagnose emulation problems and give more specific infos to pass to devs for looking at

### Revision 655

> Fix up the last revision for Linux.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Oops I forgot the GCC magic throw() fix. &gt;_&lt;
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That's all right; I'm starting to get used to the general nature of things that Visual C++ likes, but cause gcc to throw() fits.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh, and the reason why I deleted #include &lt;sys/mman.h&gt; is because it's already in LnxSysExec.h.
> 
> And I'm off to work. Hopefully things won't be too broken when I get back...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yeah that's fine.  I figured it was already included but couldn't really test to be sure, so I made the note so you'd know to delete it or whatever. :)

### Revision 656

> LilyPad:  fea...@yahoo.it's suggested changes for ICC compatibility

### Revision 657

> SPU2-X: Fix for DMC1, closing  Issue 17  once and for all; also added ICC patch
> from  Issue 75 .
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> By  Issue 17  I mean  Issue 18 . &gt;_&lt;  I'd fix that, but last time I modified a commit log, it wiped all of our user comments.
> 

**[trigunflame](https://code.google.com/u/trigunflame/)**
> 
> This comment is off-topic to this revision but not really relevant any where else either.
> 
> I was doing some digging around on assembly optimizations (bored, trying to learn). I happened to come across this site (http://www.agner.org) by Agner Fog, Ph.D; he's written some papers, proposed theories etc..
> 
> Anyway, I came across a part of the site where he keeps an 'optimized' asm library of various functions such as quote:
> 
> &quot;This is a library of optimized subroutines coded in assembly language. The library contains faster versions of common C/C++ functions such as memcpy, memmove, memset, strcpy, strcat, strlen, etc..&quot;
> 
> I know you have an optimized version of some of these already in pcsx2; had support for sse2/sse3 optimized versions and in another zip file gave insight on future optimization in regards to sse5/avx.
> 
> Anyway the relevant files are @
> http://www.agner.org/optimize/ &lt; Optimization Page
> http://www.agner.org/optimize/asmlib.zip &lt; Lib &amp; Source
> http://www.agner.org/optimize/asmexamples.zip &lt; Comments about Future Optimizations
> 
> Sorry if this stuff is of no use. I wouldn't doubt you had seen it before.
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Yep this work. Great job.
> I have a question for jake.
> Do you know if this is common in programming that you compile stuff and it work a way then you compile it again and the result may be different?
> Thats see to what happen to me with my &quot;suposely fix&quot;
> first time I compile it make a working DLL for dmc. THe second day, I compiled the same code and it didnt work :/
> Thanks.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> @Wagnard: Admittedly, your &quot;fix&quot; was a pretty dangerously random thing, and I have no idea how it actually ever worked. :)
> 
> @trigunflame: Thanks for the info!  Great stuff.  I've been wishing for a good optimization info source.
> 

**[trigunflame](https://code.google.com/u/trigunflame/)**
> 
> Glad to know it could be of use to you. From what little I've read from the papers, this guy really knows his stuff.
> 
> Hopefully it will help you and the others gain some insight and tips.
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> @jake hehe I know. Its was kinda random. I took some code from the working old revision in playground and patch them in.
> I guess I just got ultra lucky.

### Revision 658

> Set up the x86 emitter so that it always uses MOVAPS over MOVDQA.  This
> generates slightly faster code since movaps is 1 byte shorter than movdqa (both
> instructions are functionally identical).  The optimization is optional via
> AlwaysUseMovaps defined in ix86_sse.inl
> 
> Enabled optimization stuff for zlib and bzip2 projects (Release/Devel build
> targets).
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> I hear, that MOVDQA have one advantage over MOVAPS on AMD processors (when moving fro reg to reg).
> 
> p.S. There is also one difference in Real Mode :-).
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Screws Shinobi's FMV :) Sorry
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Persona 4 FMV too.
> 

**[voidsen...](https://code.google.com/u/107070912382650347215/)**
> 
> if i'm not mistaken this also breaks fxii when entering the ingame menu
> 
> http://i97.photobucket.com/albums/l230/kebrus/bug.jpg
> 
> i'm not really sure if it was this revision specifically, but since it's breaking other games i thought it should be related (it's somewhere between r634 and r662 :P )
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> FFXII problem is caussed by r651.  I'll fine an issue and assign it to tmkk.

### Revision 659

> Fixed a problem that VU clip flag wasn't propagated correctly between recompiled
> blocks in some cases. SPS in Rule of Rose will be fixed by this.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> And one more SPS game down. Great job! :)
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> I don't know why but this rec screwed Shinobi FMVs
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Is that confirmed to be caused by this revision?  Ie, did you check r658 also to see if it had the same problem?
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Sorry I made a confusion. It's rev. 658 that screwed Shinobi's Fmv. Thanks for fixing Rule of Rose anyway.
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> YAY
> Many thanks for you tmkkmac!
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> I suspect this revision for breaking God of war.
> There is a lot of SPS
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Change my &quot;suspect&quot; to confirm. rev 658 work and not this one
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Look's like yuo've broke old VU CLIP Gamefix for God of War *we need it once again*

### Revision 660

> Fixed a bug in r658 caused by some sloppy macros.
> Win32: Moved various debugger-related dialogs into a new debugger.rc file, to
> help reduce clutter between both the std resources and the debugger resources.
> 

**[s2d4thew...](https://code.google.com/u/100807966303897968669/)**
> 
> debugger.rc(3) : fatal error RC1015: cannot open include file 'resource1.h'
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Woops, I totally botched the commit for the new .rc file. ;)

### Revision 661

> Proper uploading of new debugger.rc and it's header file. :)

### Revision 662

> Linux: Fix  Issue 78  (Pcsx2 crashing if you change graphical plugins).

### Revision 663

> Fixed the problem in recompiled version of PPAC5/PEXT5. I forgot about the case
> with Rt == Rd.

### Revision 664

> SPU2-X (Linux): Did some preliminary work on the Alsa driver.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Cool. That'll help a lot...

### Revision 665

> Nneeve coded a new FPU clamp mode &quot;Full&quot; that can help some games which wouldn't
> work with the other modes.
> This fixes the Digimon menu for example (Gamefix will stay a while longer
> though, until we confirm ingame is fine as well).
> He also updated the advanced dialog a bit.
> 
> Remember that this mode can break games if VU clamp is below &quot;Extra + preserve
> sign&quot;
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> &lt;nneeve&gt; it fixes FFX's reversed controlls on some screens (like the airship)
> &lt;nneeve&gt; it fixes klonoa 2's green balloon positioning
> &lt;nneeve&gt; it fixes ape escape 3's backgrounds (not to be confused with tmkk fixing the major SPS issues with the game a few revisions back)
> 
> it's likely to fix other things as well.
> As said, a few games may have issues when &quot;full&quot; is enabled in EE but &quot;extra+sign&quot; isn't enabled in VU. Ar tonelico is one such game.
> The games listed above seem fine even with EE at &quot;full&quot; and VU at &quot;normal&quot;.

### Revision 666

> You might need this one as well :p
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> I'll include my comment about the &quot;Full&quot; option here as well:
> 
> &lt;nneeve&gt; it fixes FFX's reversed controlls on some screens (like the airship)
> &lt;nneeve&gt; it fixes klonoa 2's green balloon positioning
> &lt;nneeve&gt; it fixes ape escape 3's backgrounds (not to be confused with tmkk fixing the major SPS issues with the game a few revisions back)
> 
> it's likely to fix other things as well.
> As said, a few games may have issues when &quot;full&quot; is enabled in EE but &quot;extra+sign&quot; isn't enabled in VU. Ar tonelico is one such game.
> The games listed above seem fine even with EE at &quot;full&quot; and VU at &quot;normal&quot;.
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> Another one &quot;revision of the beast&quot;... :-) Congrats...
> 
> PS: Sorry, even if I've read RevisionReviewEtiquette :-)
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> And adding the new sourcefile into atohell configuration file, so it could be compilable under Linux. I don't know -- windows does not require exact listing of all sources?
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Sorry, I don't touch linux stuff. I'd break it instantly.
> Linux compilers, makefiles, configuration files and command switches all look like some alien language to me :D
> 

**[stav...](https://code.google.com/u/108927539879842369222/)**
> 
> This change (the EE &quot;Full&quot; Mode in particular) appears to fully resolve  Issue 46  with Animaniacs, a quick run through the first couple maps has showed that no flickering polygons or other trace of SPS is present in that game, I'll try to check and see if it's fully playable now.
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> Magic number revision :p
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> Comment by ramapcsx2, Today (61 minutes ago)
> 
> Sorry, I don't touch linux stuff. I'd break it instantly.
> Linux compilers, makefiles, configuration files and command switches all look like some alien language to me :D
> 
> XDDDDDDD
> that from the guy who learned programming for pcsx2 on the hardest way I can imagine^^
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Actually, adding a file in Linux is pretty easy. Most of the folders in pcsx2 have a Makefile.am file in them, and near the bottom, you'll see all the headers and cpp files in the folder listed, separated by spaces, with \ symbols at the end of the lines to tell it that there's more filenames on the next line.
> 
> All that has to be done is adding the file name in the list. But I can do it, of course...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Thanks for the explanation, arcum.
> Still, I'd like to take you up on your offer, especially sine I can't test anything I do in regards to Linux.
> 
> (No, I'd rather not fight with some distribution in a vm or stuff like that ^^)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Hey, Jake writes whole Linux files without testing them. :)
> 
> Actually, though, any time I update, I always look for files added to the svn, and add them to the appropriate makefile, so it's no big deal.
> 
> Adding things to the advanced dialog box is trickier for me really. Mainly because I have to connect what you do in the gui to what the Windows code says, which isn't always obvious...
> 

**[bfb...](https://code.google.com/u/100434910384771605501/)**
> 
> It fix lot of things in ICO
> 1)intro doesn't freeze now.
> 2)FFX was not the only game with &quot;reversed controls bug&quot;
> 3)Small graphic bug with dissapeared geometry also fixed.
> Thanks. :)
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> Yes, I've already noticed it myself...
> Guys, this build is awesome, best of all!!! Maybe it's because of it's number?.. :-)
> 
> Does all that mean that we must have top-of-the-line PCs to be able to play most games WITH good fps and WITHOUT glitches when we enable &quot;Full&quot; EE clamping and &quot;Extra+sign&quot; VU clamping?.. When I enable theese most games run 2 times slower at least...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> The &quot;more&quot; clamping you do, the more pcsx2 behaves like the ps2 would for special cases.
> So yeah, if it wasn't so expensive to use, we'd just put it all on maximum and remove the options :p
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Well FULL on my pcp didnt seem to affect compared to none. :)
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Good work!! Too bad it didn't fixed Shinobi SPS.. Damn game. =p It simply refuses to get fixed :)
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> Basically, EE's &quot;Full&quot; doesn't slow down things much (a few FPS might be gone for a few games). But it's not fully compatible with VU clamping options aside from &quot;Extra + sign&quot;. And that's slow (very slow if you don't have SSE4.1)

### Revision 667

> Added Nneeve's fix for some issues in VU pipeline. SPS in Arc The Lad will be
> fixed.
> 
> Added a temporary gamefix option for God of War, which has been broken since
> r659. Anyway I'll fix this problem in a proper way.
> 

**[tmkkmac](https://code.google.com/u/tmkkmac/)**
> 
> And as usual, linux part is not touched.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> UI changes are done mostly in Glade-2 (or 3), and I'm not even sure that runs on Windows, so not a problem...
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Arc the Lad Fixed! Now I would have another testgame.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Thanks!
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> Arc the lad fixed? AWESOME.

### Revision 668

> Fix Linux, and update to match gui changes.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> For those curious about how the Linux end works, all the changes made to pcsx2.glade were made by a program called Glade. It then generates interface.c &amp; h, callbacks.c &amp; h, and support.c &amp; h.
> 
> The other changes were done manually...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> It is theoretically possible to dispense with the c files I mentioned, and generate the gui from that glade file, incidentally. The times I've tried to switch over to doing that have resulted in nasty segfaults, though... :(
> 
> It's due to having to be *really* careful about threading issues.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> You made a &quot;full&quot; radio independent of all others -- it stay always turn on.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oops; didn't notice that. I'll take care of it.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Weird; the copy of glade 3 I have isn't letting me change radio groups; it just stays blanked out. Guess I'll use glade 2, instead...

### Revision 669

> Pontifice from our forums fixed some cheating related code he wrote for pcsx2
> earlier.
> This supposedly makes using codebreaker / ar max cheats more reliable :p
> 
> Thanks for that, Pontifice ;)
> 

**[Makotech...](https://code.google.com/u/114789650592912417678/)**
> 
> through codebreaker.elf? or patchfiles? patchfiles always need help... :) thanks
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Given what code was modified, it would be patchfiles.

### Revision 670

> minor emitter fix and dialog text tweaking.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> hah, I wonder how my search/replace missed it?
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> nah they were added after your search/replace.
> nneeve added new emitter instructions for his fpu fix, and forgot to change them ;p

### Revision 671

> Quick fix for r668; the new radio buttion hadn't been assigned to that group.

### Revision 672

> backup, just ignore this

### Revision 673

> necessary change to properly compile microVU's templates (c++ is picky with
> templates :p)
> 

**[Xeli...](https://code.google.com/u/111226943598339957997/)**
> 
> How much longer do you suppose until this is actually integrated?

### Revision 674

> i assume these headers aren't needed anymore but were accidentally left in VS
> project file :p

### Revision 675

> Major GUI API Cleanups.  Most likely buggy as all hell.
> * Moved most of the shared code between the two GUIs into platform independent
> source modules (System.cpp, Saveslots.cpp, and RecoverySystem.cpp)
> * Created two new namespaces which house functions that need to be implemented
> by OS/platforms: HostGui and HostSys.  HostGui is useful -- HostSys I'm not sure
> I'll keep around in the long run.
> * Moved keyEvent struct from PS2Edefs.h to PS2Etypes.h
> * Many improvements to the logic flow of the GUI (should be a little less
> fallible).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yep. Given that once I got it compiling, no keys worked while running the emulator, and I got lots of messy warnings when saving, buggy as all hell.
> 
> Fixed the first, and I'm working on the latter.
> 
> Like the abstraction, though.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Well, tracked down what's happening when the segfault happens, anyways.
> 
> It tries to save a slot, States_Save gets called, which then calls SaveToFile. g_RecoveryState is NULL and g_gsRecoveryState is NULL. g_EmulationInProgress is true. So it calls States_Save, which calls SaveToFile again, ad infinum...
> 
> This also tells me that a variable isn't being set properly somewhere in the Linux files...

### Revision 676

> Damn buggy TortoiseSVN &gt;_&lt;

### Revision 677

> Savestate version upgrade and stability fix -- added some vars that the SPRdma
> might like to preserve between states, and removed some old hacky VM-related
> stuff while I was at it.
> 
> Fixed up the Saveslot detection somewhat (File:Load &gt; menu now greys out
> unavailable saveslots).
> 
> Applied ICC fixup patch from  Issue 84 . :)
> 

**[trigunflame](https://code.google.com/u/trigunflame/)**
> 
> I keep getting errors like these with ICC on gsdx for some reason, trying to figure out what's causing it.
> 
> Any idea? Here's a link to the output thusfar.
> http://trigun.linkpc.net/console.txt
> 

**[trigunflame](https://code.google.com/u/trigunflame/)**
> 
> Ah, fixed it; was the same issue as jdastridge; had to to enable restrict support.

### Revision 678

> Gah!  I forgot a line in my prev commit, so the SPRdma savestate fix wasn't
> actually being used.  Btw, this *may* fix unstable savestate problems
> experienced in many games, including FFX and SMT3:Nocturne (but it;s so random
> it's hard to know for sure).

### Revision 679

> Linux: Get everything compiling again. There is still a nasty crahing bug or two
> from r675, in particular when using the menus for load and save states rather
> then keyboard commands. I'll work on fixing that tomorrow, but wanted it to at
> least compile and run.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Gah, the pad plugin API is such a crapfest.  I tried to do the one thing to fix the double-key problem that happens whenever you have 2 mismatching pad plugins, but it doesn't work either because some PADs don't return null.  Maybe I can fix it yet...
> 
> Also, sorry for forgetting to go back and remove ExecuteCpu().  I ended up refactoring code like 5 times, and by the 4th or 5th time my win/linux changes were completely out of synch -_-
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> It could partially be ZeroPad, too. Keep in mind that it's the only pad plugin for Linux. I have an issue or two with it otherwise, but I think it's the SDL api it uses for joystick input...
> 
> No problem on the ExecuteCpu()s. The one that's really worrying me right now is the fact that OnStates_Save (which is called when a savestate is chosen from a menu) crashes pcsx2. It works fine from the keyboard.
> 
> I mainly committed now rather then waiting because people start filing bugs if I leave the Linux version totally broken for more then a few hours...

### Revision 680

> SPU2-X: Resorted the mixer so that it's a little faster, and will be easier to
> apply some SSE2 opts in the future.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> What I did here is set it up so that the mixer is organized into a set of smaller loops, instead of one huge unrolled loop.  This makes the code much more cache friendly.  Additionally, I've sorted all the data so that it can have SIMD optimizations applied to it in the future (although I may have overlooked some alignment requirements in V_Core... &gt;_&lt;)
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> I hope all that optimizations will not break DMC1 again... ;-) Good luck anyway...

### Revision 681

> SPU2-X: Fixes alignment condition for SSE2-dependent members of V_Core.  I
> wanted to sneak this in quick since to do it later would have meant another
> savestate version.

### Revision 682

> pork chop sandwiches!
> 

**[fnh800](https://code.google.com/u/fnh800@gmail.com/)**
> 
> GI Joe - Pork Chop Sandwiches ?
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> It's great that you're still working on MicroVU :)
> Good luck
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> fnh800: indeed ;p
> 
> ntcong.it: thanks :D

### Revision 683

> IPU Bug/Feature fix: Pseudonym has coded a new yuv2rgb decoder which is up to
> IPU spec (which differs slightly from MPEG spec).  Improves color hue/saturation
> on many vids, and is a bit faster too.
> 
> Dynarec: Removed RET2().
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> Good Job!
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Right now Linux accepted only PCSX2_ALIGNED16(u16 C_bias[8])  format, no
> PCSX2_ALIGNED16(u16 C_bias)[8]. I could be a bug here, or in ALIGNED realisation.
> 

**[sudonim1](https://code.google.com/u/sudonim1/)**
> 
> Oh, you're right about the aligned macro, my mistake.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> As usual, I see the comment mentioning the problem after working it out... :)

### Revision 684

> Tagged the 0.9.6 Official Release, in all of its glory.

### Revision 685

> microVU stuff
> 

**[valeri...](https://code.google.com/u/102305317514802118637/)**
> 
> god of war no longer works properly
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> When this new mirovu stuff get in action what should we expect?
> Is it supposed to help the speed?
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> @valeriok9.
> The gamefix is back for god of war. Check if you have it enabled.
> 

**[valeri...](https://code.google.com/u/102305317514802118637/)**
> 
> @Wagnard28
> sorry I had not seen who had been reinstated the GameFix

### Revision 686

> Linux: Fix compilation and a typo in my last commit.

### Revision 687

> Pseudonym Crazy-Opts Projects Inc presents: Improved block managers for EE/IOP
> recompilers!  Basic asm optimizations combined with a technique of replacing
> NULL/invalid pointer checks with a direct link to a JIT dispatcher.  A collab
> effort on irc produced this gem, which improves speed on all accounts, and even
> makes the linux .S files uber-simple and clean.  (no more wondering if they're
> broke or not!)
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> You forgot to change Linux #ifdef part for psxDispatcherReg!
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> And you made
> 
> .global JITCompile
> 
> instead
> 
> .global iopJITCompile
> 
> in R3000A.S
> 
> Afther this two fixes, Linux build is compilable again
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I'll patch that up. Having this code actually be the same for Linux and Windows is great, though...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Seems like there are quite a lot of &quot;IOP Recompiler data reset&quot;'s now, though...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yea the recClears aren't optimal, but then they're not critical to performance either.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> As long as it doesn't add a performance hit... I was just startled to see it printed a dozen times within minutes of starting up a game...
> 

**[sudonim1](https://code.google.com/u/sudonim1/)**
> 
> There was some communication mixup, the patch was just a snapshot of my working dir and wasn't commit ready.  It's buggy because it's buggy.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> This breaks ICO

### Revision 688

> Linux: Quick fixes to the new .S files, and did a mild cleanup of the recLUT
> macros.
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> these 2 revisions broke grandia 2.

### Revision 689

> Experimental commit!
> Hacked in a way to make GSdx change the renderer on the fly.
> When you press F11 it will switch to DX9 sowftware rendering.
> Press it again to get back to the setting you were using before.
> 
> Notes:
> -For this change I had to modify a few lines in GSdx. If that's not acceptable
> we can do more drastic measures and modify the gsdx.ini :p
> -F11 is currently also used for doing gsstates in debug modes, it will likely be
> changed.
> -When in dx10 hardware + fullscreen mode, pressing this key will crash GSdx.
> Sorry.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> And why this should broke linux build too?
> extern bool renderswitch -- it does not defined. I prefer that such variables be defined in os-independent files, and externed in os-specific.
> 

**[chuuey](https://code.google.com/u/chuuey@gmail.com/)**
> 
> just tested this new feature with Persona4 and FFX, seems stable and there are no problems switching between two states, also there could be a note in the main window somewhere that we're in the software mode currently, or in hardware mode, anyway this thing helps pass some low fps moments with hardware mode etc, good work :)
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Zeydlitz:
> Ok, complaint noticed. It will get changed anyway.
> This commit is to show what i wanted to do and it's not final in any way.
> 

**[drkIIRaziel](https://code.google.com/u/drkIIRaziel/)**
> 
> Zeydlitz:
> I prefer that linux isn't supported at all, but i don't write to comments about it.Be happy with what you get, and if you have any complains about how the project works either write your own ps2 emulator, or use the last release.Svn is for developers, ppl with no life, and internal testers that can understund what wip means.
> 

**[MadRabbi...](https://code.google.com/u/115811952857174193111/)**
> 
> Nice Hack. ATV Offroad Fury 4 playable very simple now, thanks.
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> RAMA! You did it! :P
> Yeah, as I said: gabest doesn't accept any feature requests :P

### Revision 690

> Better implementation of MSVC's _SCL_SECURE macro, plus some PrecompiledHeader.h
> cleanups.

### Revision 691

> Patch up the last few commits for Linux.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> @arcum: Did you notice the cool new &quot;noprefix&quot; thing I found?
> 
> No more evil %'s!  Yay :D:D
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, I saw that. Might go through and apply that to the rest of the Linux assembly, just to make keeping it in sync easier...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> On the other hand, it decreases my position as purveyor of evil in the pcsx2 code... :)
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Thanks a bunch, arcum. I'll make sure to care for these defines when the thing gets changed ;)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> No problem. I thought about just adding the code to Linux, but unless the directX and openGL versions of ZeroGS get unified into one plugin, I didn't see a need...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Plus, this is specific to Gsdx.  ZeroGS plays most FMVs well enough in either mode.  GSdx doesn't replay some vids correctly (sometimes not at all) in hardware mode.

### Revision 692

> Added Path::GetFilenameWithoutExt, and fixed some other PathUtil API layouts.

### Revision 693

> Remove lots of evil %'s.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I skipped any code that wasn't in intel syntax. And I'm pretty sure that first one should have been in intel syntax, but I wasn't as familiar with assembly in gcc at the time...

### Revision 694

> pcsx2: -highpriority switch, other processes generate too much noise and I
> cannot trust my performance counters without it :P
> 
> GSdx: nothing new just committing a few cleanups and my findings on AA1 before
> doing it, tested a few things with ps2dev on a real machine, got really strange
> results when not using the standard 0 1 0 1 blending mode, but it doesn't seem
> harder to implement than a line drawing (which it is), and only adds a few extra
> pixels here and there, should be fast at least.

### Revision 695

> Added googlecode's sparsehash / densehash classes, which may or may not be
> useful in the future.
> 
> Removed various instances of legacy VM code that is no longer needed for
> reference purposes.
> 

**[Lothar...](https://code.google.com/u/113151306309496973869/)**
> 
> Missing HashTools.cpp

### Revision 696

> Added missing files from prev commit.
> 

**[Lothar...](https://code.google.com/u/113151306309496973869/)**
> 
> Thanks
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> Break the ICC build, i've posted the patch in the  issue69  .

### Revision 697

> Linux: Some work on the plugin code.

### Revision 698

> Made the GSdx render switch thing a bit cleaner, moved it where it belongs
> and changed the hotkey to F9. (Sure hope no plugin uses that yet :p )
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> changed the code a bit :D
> 
> if (mt == 2){ //pcsx2 sent a switch renderer request
> //renderer = 1; //DX9 sw
> renderer = AfxGetApp()-&gt;GetProfileInt(_T(&quot;Settings&quot;), _T(&quot;switchto&quot;), 0);
> mt = 1;
> 
> and it works.
> 
> set switchto=7 in the gsdx.ini and press F9 in Valkyrie Profile 2 when you're in Solde, you'll see this game is so damn much GS dependent.
> 

**[juniorth...](https://code.google.com/u/100518587609715333904/)**
> 
> It seems Ridge Racer V (PAL I think) doesn't like this hard/soft render
> change mode on the fly at all. The game is hanging in the intro FMV.

### Revision 699

> Move the configuration section of Misc.h to a new file, Pcsx2Config.h.

### Revision 700

> Fixes for the new block manager optimizations by Pseudonym.
> There's a bit more speed even :)

### Revision 701

> Nneeve patch for &quot;Full&quot; FPU, improves some clamping and adds missing values to
> the savestate info.
> 
> Savestates: Pcsx2 now errors when it encounters a savestate made by a newer
> version of pcsx2.
> 
> Added a new SafeList type to the SafeArray collection (not well tested yet).
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> I hope &quot;version&quot; -- is savestate version, not revision number?
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> You use IfDevBuild, that defined in System.h in SaveState.h, but I don't see any signs of #include &quot;System.h&quot; in it.

### Revision 702

> Buged my last commit (as usual).  This one fixes savestate support. :)

### Revision 703

> More block manager fixes/optimizations by Pseudonym.
> This should be the last one (but you never know :p ).
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> Wow that's a lot less multiplications.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Well the *2 muls don't really matter mcuh, except that they save the CPU from having to use as many temp registers.  But it does mean that Pcsx2 uses almost 50% less ram now!
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> And new function iopJITCompileInBlock -- should be added in NakedAsm.h and aR3000A.S.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Sorry, two functions: JITCompileInBlock too :-). In aR5900.S and NakedAsm.h
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> And after that the PCSX2 is crushed right after the start in Linux, because I overlook this *2 part form .S files. But yes, At the end I was able to compile it under Linux
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> Excellent, these recent commits stop the Jak games crashing, they now show an &quot;Impossible block clearing failure&quot; instead, which i prefer to be honest lol
> 

**[silicon...](https://code.google.com/u/106377873407375563112/)**
> 
> Zeydlitz: could you attach a quick diff?
> Fixed the NakedAsm.h part myself just fine, but I am not able to fix the asm
> files.
> 
> thanks
> 

**[silicon...](https://code.google.com/u/106377873407375563112/)**
> 
> Zeydlitz: forgot to say, don't bother if it currently crashes on Linux.
> I am not sure I understand whether it does or not from your post.
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> It does run (one of the) Jak games in release mode, it seems
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Don't worry about it, I'll be committing a fix shortly. I just finished comparing aR3000A.S to iR3000A.cpp and aR5900-32.S to iR5900-32.cpp, and fixing anything I saw that was changed.
> 
> I've been able to start up a few games; I'm just going to do a bit of cleanup before committing, though.

### Revision 704

> Fix for games which start VIF1 off while the DMA is paused (Crash of the Titans
> being one of them)
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Jak3 now also loadable
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> You will probably find that was fixed in one of the recent Recompiler dispatcher fix/optimizations
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> Hi,refraction
> glad to see you working for pcsx2 :P
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> the revision seems fix the unstability issue for fatal frame when framelimit disbaled

### Revision 705

> Fixed bug in VIF causing Tenchu &quot;weapons&quot; and some backgrounds not to be
> displayed which was introduced in r454
> 

**[saku...](https://code.google.com/u/103038722609933226153/)**
> 
> Tekken5 crash on R705.
> 

**[stav...](https://code.google.com/u/108927539879842369222/)**
> 
> Yup, I confirm the Tekken 5 CTDs before showing the &quot;Loading memory card&quot; in r705, as well as r709. I think r705 might be one of the first versions to have this problem, because r700 didn't crash for sure. Reporting this as an issue as well.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> It seems the VIFDMA's modification must be very careful.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> can you please check earlier versions.  The changes made here should NOT cause CTD's
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> please recheck on r713
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> tekken5 works on 713 again

### Revision 706

> Linux: Fix up the .S files to match recent changes. Make changes to SafeArray to
> avoid compiler warnings on every file.
> 

**[silicon...](https://code.google.com/u/106377873407375563112/)**
> 
> thanks arcum,
> sadly I am getting this at any game just after the bios intro:
> 
> terminate called after throwing an instance of 'R5900Exception::TLBMiss'
> Aborted
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Odd. Everything seems to be working properly for me, and I tried messing with a buch of settings to see if it was a setting somewhere.
> 
> Though it might be worth deleting pcsx2.cfg, just in case something crept in...
> 

**[silicon...](https://code.google.com/u/106377873407375563112/)**
> 
> I tried that but I get the same behavior.
> 
> The games I could test are &quot;Saint Seiya&quot; (both sanctuary &amp; hades (EU PAL))
> and &quot;Hokuto No Ken&quot; (Jap/NTSC).
> Hokuto no Ken has sound but no video(black screen), I think it's a zerogs
> problem.
> The Saint Seiya games crash with this:
> &lt;snip&gt;
> # Initialize FPU ...
> # Initialize Scratch Pad ...
> # Restart Without Memory Clear Done.
> EE: Unrecognized op dc
> EE: Unrecognized FPU/COP1 op 45100000
> branch 10250043 in delay slot!
> branch 10250043 in delay slot!
> terminate called after throwing an instance of 'R5900Exception::TLBMiss'
> 
> They were working fine some revisions ago.
> I have Multithreaded GS on.
> If anyone can test those games on windows, it would be great.

### Revision 707

> wheeeeeee
> time for some fun edits :D
> 

**[laurence...](https://code.google.com/u/115428379394404957410/)**
> 
> wheeeeeeeeeeee!

### Revision 708

> implemented alot of microVU shit...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Hey!  There might be kids reading this changelog someday!
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Kids generally excrete, too, contrary to populate belief.  I'd be more concerned about the effect of a non-capitalized &quot;I&quot; on their fragile psyches.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> I like this changelog :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That's not all to worry about; this commit also contains nudity. Look carefully in the diffs in one of the files, and you can see the exposed end of a naked function.
> 
> This is clearly not a kidsafe commit. :)
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> lol
> 
> this commit is Rated 'R'.
> May contain adult themes, adult activity, hard language, intense or persistent violence, sexually-oriented nudity, drug abuse or other elements not suitable for children.
> 

**[zman...](https://code.google.com/u/111295970570199732937/)**
> 
> I've been watching the svn for a while but never created an account until now. I'm 14, which is probably the closest to a kid you will get.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Has cottonvibes scarred you for life?  If so, do you have any objections to being scarred for life?
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> Don't forget the question if you're scarred was it more the &quot;I&quot; part or the part about excretes XD

### Revision 709

> LilyPad:  Safely exit fullscreen on escape hack now sends the escape back to
> PCSX2 as well after un-maximizing the GS window.
> Minor changes to the general config screen's hack section.

### Revision 710

> implemented more microVU 'crap' :D
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> ICC build was broken again
> 
> HashTools.cpp
> 1&gt;..\..\HashMap.h(622): error: argument list for class template &quot;HashTools::Dictionary&quot; is missing
> 1&gt;  	UnicodeDictionary( const Dictionary&amp; src ) {}
> 

**[RebelliousX](https://code.google.com/u/RebelliousX/)**
> 
> cotton: let me guess, Rated X this time!
> 

**[spam.Sai...](https://code.google.com/u/107111029825720561696/)**
> 
> @junrgao just apply the patch from https://code.google.com/p/pcsx2/issues/detail?id=69 this will fix the icc build. the error originates from rev696.
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> yep, i already submitted a patch, but is waiting for someone to apply it. :D

### Revision 711

> A fix for some VU clamp functions, by Nneeve.

### Revision 712

> Fixed a bug in the new patch code introduced in r669, and applied a patch for
> ICC from  Issue 69 . Thanks, feal87 :)

### Revision 713

> Fixed a silly error (on my part) which stopped the Gran Turismo games loading,
> looks like it was the same reason Tekken 5 broke too.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> This should fix ATV Offroad as well and any other games which experienced crashes/infinate loops on r705
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> hope this revision will not break other games :P
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> It shouldnt do, was a massive mistake in 705 which i overlooked, so any games broken in the process should be resolved ;p
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Yes, Offroad is fixed. Thanks.
> 

**[stav...](https://code.google.com/u/108927539879842369222/)**
> 
> Tekken 5 works nicely now, thanks! :)
> 

**[zman...](https://code.google.com/u/111295970570199732937/)**
> 
> Yay! Gran Turismo!

### Revision 714

> SPU2-X: Fixed some problems with saving/loading states, when loading from old
> savestate versions.
> 
> Pcsx2: Small speedup for the IOP's recClearMem (used a forceinline to cure
> MSVC's laxidazical inlining)

### Revision 715

> added some missing CRC's for the ffx hack when MTGS is enabled
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> What games does the FFX hack break when it's on, anyway?
> Why not make it a gamefix instead so that people would want to get rid of it?
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> I believe this is exclusive to FFX, that's why.
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> Well from what I read in the documentation, the FFX hack seems correct. I once asked around what the FFX hack breaks but nobody knew. I didn't ask refraction, though. So I guess I am now.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Pretty much, this section of code predates the gamefix dialog. This fix is turned on for FFX, FFX-2, and Harvest Moon.
> 
> There's also a gamefix specific to Erementar Gerad, and the path3hack for Sprint Cars and Flintstones Bedrock Racing hardcoded in there. Crazy Taxi and Spacefisherman used to be in there, too, but the hacks they turned on have been removed by now.
> 
> This function is one of my pet peeves, actually. And you are right, they probably ought to be in the game fix menu. Bet we'd get a lot of complaints if we moved it, though...
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> NLOOP hack breaks the bios :p
> 
> im guessing there is potential to break other things until its worked out why that breaks the bios
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> That's odd.. It doesn't seem to break the bios at all over here... I tried both executing the bios through the null plugin and run-&gt;execute and I see no difference.
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> This is with g_FFXHack replaced with 1, MTGS mode and GSDX's nloop hack on.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> try without MTGS mode and the black tick in GSDX
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I tried and the BIOS works fine with the nloop hack enabled, both through MTGS or without MTGS.
> 
> I think this problem was fixed a while back.  Cotton and I fixed some bugs related to the processing of the XGKICK and GIFtags, and I had a hunch back then that it probably solved NLOOP issues.  Unless someone can find any breakages, I'm thinking we might be able to retire this one.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> If we retire it, I'd suggest we add two patch files to replace the 2 crcs with the path3hack, and that we just drop the VUFIX_XGKICKDELAY2 hack entirely. Then we could get rid of the function.
> 
> The path3hack is already in the patch system, iirc, and the kick delay hack only effects erementar gerad, a game that has scrambled graphics on several scenes, and only runs on ZeroGS.
> 
> I'd assume that since it's in the VU code, that function is slated to be rewritten at some point, anyways...

### Revision 716

> Don't try this.It will bite you.And it'll be your fault.
> 
> --removed most of the code from iR5900-32.cpp
> --Added blockmanager.cpp/h that i worked on before
> 
> keep in mind, this is a wip attempt to update/rewrite the rec (eerec), and it
> won't even compile.This is the last warning i'm going to do for non devers,
> you'll have to check the URL of the changes on your own to decide if any commits
> are for this branch or not.If you can't live with that then stop reading the svn
> changelog.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Ok, it wont work. I think people get it :p
> Keep going :)
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> get what? *compiles*
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Oh-oh. So you rewrite assembler part in r5900? I better wait, until you finish, because for Linux this stuff should be merged.
> 

**[drkIIRaziel](https://code.google.com/u/drkIIRaziel/)**
> 
> I don't code for linux, someone else will have to port it over.If it ever works that is.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Which would probably be me or Jake.
> 

**[shogun.n...](https://code.google.com/u/102089808588979777383/)**
> 
> I know you will do a great job here raz :)
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> new block manager?
> maybe it will fix lots of games when it is complete :P
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> i tried it and it bit me :(

### Revision 717

> A frog in a well won't know the ocean.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> this changelog is philosophical
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> heh, it was in some anime i watched:
> &quot;Translators Note: this saying expresses the idea that one can never fully comprehend anything beyond his experience.&quot;
> 
> its a pretty cool saying :D
> 
> anyways, since all my updates for the next few weeks are going to be for the new (non working) VU recs i'm working on, it'll get boring if i keep saying &quot;microVU rec stuff&quot; in the log messages :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Can certainly understand that. I get pretty bored with typing &quot;Fixed Linux&quot; over and over again myself...
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> &quot;You're cuter when you're fat.&quot; - Uzumaki Naruto to his wallet frog
> 

**[fnh800](https://code.google.com/u/fnh800@gmail.com/)**
> 
> http://www.afroginawell.com/ lol
> 
> Pork Chop Sandwiches is more interesting :P
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> The caged whale knows nothing of the mighty deeps. If it makes you any happier. :)
> (Terry Pratchett)
> 
> I hope this thing will become... overwhelming.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Did you say mighty or nightly? :)

### Revision 718

> Linux: Straighten up or remove a few Windows/Linux differences in the code
> (experamental), remove some dead code, fix a mistake in the Linux version of
> memcpy_amd_ (still broken, though), and change optimization levels due to gcc
> optimization induced errors.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> The -msse2 flag, incidentally, was so I could include xmmintrin.h &amp; emmintrin.h, allowing me to comment out that assembly in iVif.cpp, and just use the same code Windows does.
> 
> And I'm not sure why __builtin_bswap32 wasn't used in the first place in Mpeg.h...
> 

**[Ragha...](https://code.google.com/u/103511942133025479294/)**
> 
> Or you could use this:
> mov ebx, eax
> shr eax,16
> shl ebx,16
> or eax, ebx
> mov ebx, eax
> and eax, 0xFF00FF
> shl eax, 8
> shr ebx, 8
> and ebx, 0xFF00FF
> or eax, ebx
> 
> Or you can use pshuflb xmm0, xmm1
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> &gt;&gt; And I'm not sure why __builtin_bswap32 wasn't used in the first place in Mpeg.h...
> 
> I think because mpeg.h was written in 1997 or something ;)

### Revision 719

> Many small bugfixes and optimizations:
> * Fixed Memcard init so that Memcard1 isn't default in both slots (oops!)
> * Fixed Memcard path logic so that cards outside your pcsx2 folder can be
> browsed/selected.
> * Fixed CDVD-to-BIOS time sync (I simply forgot a function call!)
> * Optimized yuvrgb_sse2, by using Mod/RM form instructions.
> * Win32: Same optimization applied to FreezeXMMRegs and FreezeMMXRegs (linux
> already had this optimization)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Hmmm... in ix86_tools.cpp, should I apply the same asm changes as on Windows? I already have to fix the extra ); anyways...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Nope, GCC already has the optimiztion:
> 
> &gt;&gt; &quot;r&quot;(g_globalXMMData)
> 
> That assigns the offset of g_globalXMMData to a register of GCC's choosing.  Thus, all the %0's are mapped to a register when GCC does its optimization pass.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> .. at least I'm pretty sure that's how the inline asm syntax works. I'm probably wrong or something. :S
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Think you're right; I believe the &quot;r&quot; does stand for register. I'm just used to tuning out that section of code... :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Hmmm... The changes to yuv2rgb.cpp are giving me issues. Unlike the .S files, it isn't feeling like processing the defines (though I'm sure it would if I used the same gimmick ix86_tools does).
> 
> I'm sure I can fix it, but I have to leave for work. So the Linux port'll be broken till I get home, possibly longer... :(
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> The #defines might work better as an enum{} -- I dunno.  Worth a shot.  I'll commit it in a bit and I'm sure Zey well let me know if it's broke or not ;)
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> You should install Linux, where're you from, so I can send you my Ubuntu DVD as a gift ;).

### Revision 720

> Linux: inline asm fixes.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> I am very sorry, but you could not use static variables in GCC asm :-(,
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Or enums, it looks like. Unfortunately, Since it's a workday, I don't recally have much time to fix this right now.
> 
> I was able to get it to compile by removing the static and const keywords, and then turning the enums to u32s. This resulted in most of the FMV's I tested sending pcsx2 into infinite &quot;Protected Memory&quot; loops, which is already something it seemed to be doing a certain other times, like starting up FF XII.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Protected memory cleanup. Offset 0xe169440
> ...
> 
> Essentially...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Actually, not FFXII, but I know I've been seeing it recently. I'd better get to bed, though...

### Revision 721

> GSdx: Implemented edge anti-aliasing (aa1) for software mode, bios or ffx are
> good test subjects (not many other games use it). It's still a bit slow but
> could be improved a lot by not doing 4 pixels with sse for each single edge
> pixel, that's just a lot of unnecessary texture lookups. The bios config screen
> cubes are still bogus, gs_user on aa1 isn't too helpful...
> 

**[jasperk...](https://code.google.com/u/102207869034810653480/)**
> 
> I am getting a few fps speed increase in software mode with the AA1 selected though.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> Does the hardware renderer support AA? if I disabled the AA function in the driver setting.
> and the software renderer will be the future main method?
> 

**[jasperk...](https://code.google.com/u/102207869034810653480/)**
> 
> Change the d3d internal res in the hardware renderer for effects similar to AA
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> Change internal res similar to Supersampling AA...Am I right ?.
> afaik, supersampling a bit slower than multisampling ( I read it in nForce website ), so is there any performance increase in gsdx if we use multisampling
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> This helps the BIOS edges on cubes nicely. FFX seems to use it only on geometry.
> 
> Hope this is a simple flag, and every game can be forced to use it :p
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> A question:
> 
> Only FFX and Bios screen gets advantage from this feature ?
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> @junrgao:
> yes it does, but only by your videocard driver, not by GSdx.
> 

**[gdt1978](https://code.google.com/u/gdt1978@gmail.com/)**
> 
> I can't compile this rev
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Yea, compiling everything below SSE4 is broken atm.
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> AA1 is not like the AA of directx, more like an extra anti-aliased line drawn at the edges. It enlarges objects so can't really be applied on everything, just selectively with care by the original programmer of the game.
> 
> It is less important for the hardware renderer, but at native resolution it will be possible to implement it with dx11, that passes the coverage value to the pixel shader.
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> wtf, no text wrapping, google roxx.

### Revision 722

> LilyPad:  GSDX10 + fullscreen + escape workaround that's lamer than the last
> one, but seems to work much better and should cause no issues with GSDX+DX9,
> other than a slight delay.

### Revision 723

> microVU's upper instruction implementations (second pass) finished (except for
> clip instruction)
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> No more &quot;crap&quot; or &quot;shi&quot; microVU things :P
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Does that mean it's already implemented and working on Pcsx2?
> 

**[chuuey](https://code.google.com/u/chuuey@gmail.com/)**
> 
> it means we all have to test it ;)
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> I don't think so.
> MicroVU is not yet used by PCSX2 because it isn't complete.
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> I think that MicroVU can be used ... after 1 or 2 months
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> only half part of it, the lower part is wip...

### Revision 724

> started on the lower instructions

### Revision 725

> more lower instructions implemented

### Revision 726

> something.
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> at least cotton does something O_o
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> ...from somewhere by someone...
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> it seems that the lower part was completed

### Revision 727

> Fixed a bug in memcpy_fast that caused memory corruption on blocks not aligned
> to 32-bits in length (this might fix the linux memcpy fast problem too).
> 

**[trigunflame](https://code.google.com/u/trigunflame/)**
> 
> And with that, SF:EX3's crash on load is finally fixed. GJ.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> good job
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> You've made a small mistake in comment on line  384 in fast_routines.S -- you put a semicolon (;) instead two slashes (//). But except this, everything fine.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That's why it wasn't working in Linux. Seems to work nicely now, and I just enabled fast_memcpy by default in Linux for testing.

### Revision 728

> nneeve improves the software-emulated FPU accuracy (&quot;Full&quot; mode in Advanced
> Dialog).
> Appended notes:
> * ADD in iFPUd should be bit accurate (unless it isn't. needs TESTING)
> * MUL in iFPUd with Software Emulate MUL is as much as I could get near bit
> accurate (not quite enough, probably. needs TESTING)
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> Correction : This commit adds a &quot;Software Emulate MUL&quot; option in Advanced dialog. This emulates MUL a bit more correctly but is quite slow. It's probably only useful for a hang in Tales of Destiny, but who knows.
> 
> It has nothing to do with &quot;Full&quot; mode. (&quot;Software Emulate MUL&quot; works both with and without &quot;Full&quot;.)

### Revision 729

> Minor cleanups to NTFS_CompressFile error handling, and the Linux YUV/RGB
> thingie.

### Revision 730

> GSdx: sse2/ssse3 build fixed
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> sse.h fixed but still get tons of errors on GSVector.h
> lines 1480, 1493, 1540, 1571, 2130, 2443, 2458
> 

**[Doramon1...](https://code.google.com/u/110200435036119473460/)**
> 
> could you please tell me how can I download or try this project
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> Autoran1@yandex.ru:
> 
> Which config and what errors? I have tested all and they compile for me.
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> Gabest: Any chance of looking into the cause of the race start crash in Gran Turismo 4? Been happening ever since many many gsdx revision updates a year ago roughly.
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> Note that the crash only occurs in the gsdx9 version.
> 

**[jasperk...](https://code.google.com/u/102207869034810653480/)**
> 
> @autoran1
> 
> They are warnings not errors, signed/unsighned mismatches are fine
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> gabest11:
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1488) : error C3861: _mm_castps_si128: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1493) : error C3861: _mm_castps_si128: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1493) : error C3861: _mm_castsi128_ps: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1540) : error C3861: _mm_castsi128_ps: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castsi128_ps: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castsi128_ps: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castsi128_ps: идентификатор не найден
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castsi128_ps: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castsi128_ps: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castsi128_ps: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castsi128_ps: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castsi128_ps: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castps_si128: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castps_si128: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castps_si128: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(1571) : error C3861: _mm_castps_si128: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(2130) : error C3861: _mm_castsi128_ps: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(2443) : error C3861: _mm_castpd_ps: identifier doesn't found
> 1&gt;c:\users\zerox\desktop\pcsx2\plugins\gsdx\GSVector.h(2458) : error C3861: _mm_castps_pd: identifier doesn't found
> 
> Ali this combination of errors repeats for me several times
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> Check your C:\Program Files\Microsoft Visual Studio\VC\include\emmintrin.h file. It looks like wrong\old version of this file. I have no any errors...
> BTW, what MSVS version you are using?

### Revision 731

> wxgui -&gt; New Branch! This is to be an eventual replacement gui of the future for
> Pcsx2, based on wxGui.  Initial content coming soon.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> By wxGui I meant wxWidgets. &gt;_&lt;
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> lol, i was thinking about why you were using a Tcl/Tk library. :D
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> I feel the whole pcsx2 will be rewritten :P
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> Which would be a good thing. I`d love to see the gui take a change to be more of a transparent display (ala zsnes`s gui) as that would be alot more game friendly, rather than having to start games from scratch or having to run a command to continue.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Dunno if we'll get that far.  There are problems inherent to the GS Plugin model that make it potentially difficult for us to embed the display window into Pcsx2's gui.  Ultimately it could be doable, but it'd just be a lot of work and would require plugin API changes and planning and such.
> 
> But what the wxWidgets gui will do for us here is simplify the whole win32/linux cross-platform mess.  And it should also allow us to thread the GUI (Something I would have done already except it'd break linux or get ugly with lots of platform dependent code and stuff).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> One of the benefits of doing it this way, too, is that wxWidgets uses gtk+ as a backend on Linux, and standard windows widgets on Windows. So the plugin configuration boxes will still be consistant without being rewritten, though I'm sure they'll be rewritten eventually.
> 
> And it ultimately means I can stop fiddling with the Linux gui so much, because the Linux gui will be the same code as the Windows gui, which *everyone* works on...
> 

**[coolc...](https://code.google.com/u/114440756138992974238/)**
> 
> Why you guys do not consider Qt4 as the GUI front-end?~
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> Choose Qt4, WxWidget or Gtk+ are depend on developer's choice, it's probally the same.
> afaik, pcsx2 for linux is now using gtk, gtk is x-platform rite ?, why not use gtk+ for both linux and windows version

### Revision 732

> Pcsx2-wxGui: Initial commit of &quot;non-functional&quot; gui (WIP).  It compiles but
> doesn't do anything yet (none of the menus have been bound to actions, except
> for the GameHacks dialog).  Initial wxWidgets project additions and prepwork are
> courtesy of Feat87.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> The copy of wxWidgest on the repository is for Win32 only.  It's presumed at this time that Linux will use/link to some system-global distro pre-installed/compiled or something.  I think that's how some other projects do it, and it keeps the wxWidgets install at around 17 megs instead of 50 megs needed for all the unix distro stuff.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, that's what I was planning on. That's what we do with most of the other Linux libraries, and Linux is good at handling that sort of issue.
> 
> Any version requirements as far as wxWidgets is concerned, though?
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> the actual version included is the 2.8.9.

### Revision 733

> Folder Structure change: Renamed the 'Win32' folder to 'Windows' for several
> plugins.  It's technically more correct and alleviates some confusion with the
> Win32 target/build folders generated by MSVC.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Now how about consistancy on having the plugin source in src, Src, or directly in its directory? That one's bugged me...

### Revision 734

> Pcsx2-newgui: I missed *just one* file in my last commit to the newgui branch.
> This'll fix it so it compiles. &gt;_&lt;

### Revision 735

> Fix the yuv2rgb.cpp issues, per Zeydlitz's patch in  issue 100 . fast_memcpy works
> in Linux now as of r727, so I'll leave it enabled for a while, and if it seems
> stable, I'll remove the switch for it, and have it permanently enabled.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I'm still not sure why GCC needs the volatile switch. :|
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And I am *so* going to have to do that naming trick in some of the other areas of the code that have %0's and %1's all over the place...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Beats me, but if it's what gcc wants to run, I'll go with it...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> BTW, stumbled upon this perl script:
> http://technicrafts.com/AssyXlate.htm
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Volatile is useful if you want use complicated structures in assembly. It's not 100% needed (you could remove it, and it does not crush), but someday compiler could guess about optimization of you data and rearrange it's fields. I think for MSVC it's good too -- not to try optimize such data.
> 
> p.S. I think if you wrote assembly, you know better how to arrange data, than compiler?

### Revision 736

> R3000air; New branch housing my rewrite of the IOP's interpreters and
> recompilers (also very much a WIP).  Initial commit of branched materials will
> be up in a few mins.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> It's a big project......
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I'm almost feeling left out that I don't have my own WIP branch in with nothing works yet. Guess I'll just have to share the wxgui one.. :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Please do!  Working on GUI stuff is *exhausting*, and the workload is pretty big, since we have many dialogs in need of restructuring. &gt;_&lt;
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I probably will, though not likely till Thurs...
> 
> Initially, of course, I'll probably just be getting Linux to compile it. And I consider having &quot;Run CD&quot;, &quot;Execute&quot;, &quot;Reset&quot;, and &quot;Exit&quot; to be the highest preiority commands to link up... :)
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> Are you trying to grow a PCSX2-tree with hundreds of branches?... :)

### Revision 737

> R3000air: A new IOP, from the ground up!  Currently it is Interpreted only, and
> buggy (doesn't boot, but does run some thousands of instructions before
> erroring).  I did a partial branch, which means checking this out and running it
> is tricky -- you need /trunk/common and /trunk/3rdparty, and you need to make a
> new solution file.  This is also part of my experiment to see how life fairs
> when using a partial branch as such.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I of course provide no technical support for people daring to use my broken code.  But I figured I'd give an explanation of how it's set up anyway, in case people out there enjoy torturing themselves on this sort of thing.
> 

**[christophezeitouny](https://code.google.com/u/christophezeitouny@gmail.com/)**
> 
> i have a small question: doesn't the IOP use pretty much the same processor as the one in the PS1? can't the team use code from pcsxe or something? plz correct me if i'm wrong :)
> 
> And have fun rewriting the recompilers :P
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> We are right now. I believe that's what Jake's rewriting... :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> It's not about speed.  It's about not sucking in terms of compatibility, stability, and debugging.  And ya, the IOP was originally pased on pcsx (the original), but it's not exactly high on the compat scale or the &quot;not a total hackfest&quot; scale either. ;)
> 

**[christophezeitouny](https://code.google.com/u/christophezeitouny@gmail.com/)**
> 
> well the way i see it, the IOP recompilers can be slow as hell and not prevent pcsx2 from reaching high speeds :P i mean the iop uses a 25MHz CPU iirc, and as long as it's running on a different thread, it won't hinder performance, because even if the code is very slow, any modern-day cpu will be able to emulate it afaik. So yeah it's not about speed :P
> thx for clearing up the compat thing. i used to think pcsx had a very high compat rate (yet i never played ps1 games on the pc).
> Anyways, have fun ;)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> &gt;&gt; and as long as it's running on a different thread, it won't hinder performance.
> 
> True.  Unfortunately current IOP code in Pcsx2 isn't thread safe.  That's one of the things I aim to resolve. :)
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> PCSX2 is in a great period now  !!!!
> 

**[andreabo...](https://code.google.com/u/104155387423468329075/)**
> 
> maybe one day it will boot also psx1 games :)
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> whats about the recompilers in epsxe or pSX?
> couldn't the devs share it for pcsx2?
> 
> they work more than perfect, especially in pSX.
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> i mean r3000 as the iop for PS2 Emulation, not for PS1
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> This is why the code is being rewritten, the iop interpreter/rec originally WAS the one from PCSX (the Ps1 emulator by the original team) but the ps2 IOP isnt quite the same, although it is close, it didnt work as well as it could have.  So the best thing we can do from ps1 emulation is use it as a baseline reference, as the lack of documentation on the IOP is extreme.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Indeed, documentation lackage on the IOP is annoying.
> 
> Anyways, I'm fixing bugs and making it easier to fix more bugs and reverse engineer unknowns.  And if pSX wanted to have their code open sourced, they'd have open sourced it.  Sheesh people.
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> That's why I love you guys. Keeping such a project as Ps2 emulation as open source.
> 
> Those guys who work on emulators in &quot;closed projects&quot; should shut themselves in hell and rot, kyahaha. Best of luck in the new IOP :D
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Hey Jake here is a very juicy document about R3000 instructions os PS1. Hope it can help: http://psx.rules.org/system.txt
> 

**[yan.eml...](https://code.google.com/u/115825305119878737043/)**
> 
> I think you already know this, but in case if not: http://members.at.infoseek.co.jp/DrHell/ps1/

### Revision 738

> Improved PCR/TIMR support -- fixed a case where games would try and read from
> the PCR multiple times in the same recompiled block, reuslting in bogus values,
> and fixed some sign extension errors on the interpreted version of MFC0.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> For the PCR0/1 updates I just call the new C functions from the recs, since the C funcs don't need any flushing, and the PCRs rally aren't checked that often afaik.  If it actually seems like a performance issue on some games, we can update the inlined versions later.
> 
> I doubt it'll be a performance issue tho, and only having to update the C versions makes life a lot easier. :)
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> This fixes Orphen.

### Revision 739

> Fixed a problem in the new VU clip flag code that a history of the flag is
> cleared wrongly in a certain situation. Unfortunately the problem in GoW is
> still there :(
> 
> MMI: Optimizations for some opcodes.
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> huh?
> wasn't the GOW problem just the bug in the PLZCW rec?
> i'm confused...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> This here is a different bug that popped up after a fix for the VU clip flag beeing &quot;forgotten&quot; sometimes.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> This commit breaks BIOS loading!
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> The GOW problem is not the clip flag being forgotten, but it issues double CLIP's (one straight after the other) and it has to use the most recent result to get the next calculation correct, which is why i put that bit of code in to update the flag, but due to other recent changes this no longer functions (unless you tick the option)

### Revision 740

> Added some preliminary exception handler code to the PCR's.  No point in
> finishing it right now since the rest of the EE's exception handler is still in
> flux, but at least it's ready for a quick upgrade now. :)
> 

**[pcsx2gu...](https://code.google.com/u/115712576769862784808/)**
> 
> Causes the GS window to freeze on init with speed hacks on. Not fixed in later revisions until 744 at the time of writing this

### Revision 741

> Fixed my stupid mistakes in the previous commit.

### Revision 742

> cleaned up some code (knocked off 100+ lines in Alloc.inl), and implemented
> 'ESUM' opcode.
> 
> 
> &lt;drk||Razi&gt;cotton2: write more helpful logs kthx ;p
> &lt;cotton2&gt;doesn't matter, no-one cares what i write since it doesn't effect
> anything for now
> &lt;Krakatos&gt;cotton, stop posting those useless commit comments XD
> &lt;feal87&gt;no no, please continue. they're fun, i look forward to read them
> &lt;feal87&gt;from time to time
> &lt;feal87&gt;:°D
> &lt;cotton2&gt;lol :D
> &lt;Dwarg&gt;Please spend more time making them more amusing.
> &lt;drk||Razi&gt;cotton2: it does matter
> &lt;cotton2&gt;dwarg: yeah i know!
> &lt;Dwarg&gt;drk||Raz:  Why?  They're useless for reversion testing
> &lt;cotton2&gt;i have to think of good stuff to write :O
> &lt;drk||Razi&gt;when the next vu coders (if any, ever ;p) want to look at your code
> .. and the history is full of crap
> &lt;drk||Razi&gt;that won't be much useful
> &lt;drk||Razi&gt;;p
> &lt;cotton2&gt;there won't be a next vu coder!
> &lt;Dwarg&gt;Comments in the actual code would be more useful, wouldn't they?
> &lt;cotton2&gt;my code is perfect!
> &lt;drk||Razi&gt;lol
> &lt;cotton2&gt;&gt;.&gt; &lt;.&lt;
> &lt;cotton2&gt;but seriously
> &lt;cotton2&gt;i don't think it can get better
> &lt;cotton2&gt;unless like
> &lt;Dwarg&gt;Rather than going back and comparing SVN comments to changes made way
> back when
> &lt;cotton2&gt;you want to support AVX
> &lt;cotton2&gt;or w/e intel's new SSE thing is called
> &lt;feal87&gt;and anyway AVX is like 3 years away
> &lt;feal87&gt;in that timeline pcsx2 i think will be stabilized
> &lt;feal87&gt;:°D
> &lt;cotton2&gt;yeah
> &lt;drk||Razi&gt;cotton2: just log kthx
> &lt;drk||Razi&gt;implemented y,x,z
> &lt;drk||Razi&gt;:&gt;
> &lt;cotton2&gt;thats what the diffs are for!
> &lt;feal87&gt;and anyway really its useless for this stage
> &lt;drk||Razi&gt;yea i know
> &lt;feal87&gt;until microVU is active and used by PCSX2
> &lt;cotton2&gt;i'm just implementing different opcodes though, its not like i'm
> chaning features
> &lt;drk||Razi&gt;you can tell anything from the code -- no comments or changelog
> needed.Right ? ;p
> &lt;feal87&gt;then every change should be documented for regression testing
> &lt;cotton2&gt;drk: yup!
> &lt;cotton2&gt;well
> &lt;cotton2&gt;its not like i'm changing stuff
> &lt;cotton2&gt;i'm just implementing things that havn't been coded
> &lt;cotton2&gt;so theres nothing to regress to
> &lt;feal87&gt;yep
> 

**[feal87](https://code.google.com/u/feal87@gmail.com/)**
> 
> +1 :D
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> +1 because it doesn't feature me saying any of my usual stupid IRC crap!
> 

**[drkIIRaziel](https://code.google.com/u/drkIIRaziel/)**
> 
> Now, thats helpful :p
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> +1 for lowest entropy (relative to the amount of words XD)in a pcsx2 commit ever XD
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> This thing will make my day... Really... :D
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> Lol, nice commit log :)
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> especially changelog :P
> should +2
> 

**[fnh800](https://code.google.com/u/fnh800@gmail.com/)**
> 
> I Lold, helpful indeed :P
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> I totally agree that more useful comments would be alot more welcome, as joking comments only is useless, and leads to the inability of knowing what happened on a commit unless you go and check the code, which is all just wasted time.
> 
> Alot of us do read what you write in the commit logs so it is of use to us the users of the emulator to know exactly what changes were made in the background. If all the appears in a commit is something like &quot;humpty fell off the wall again&quot; then thats completely useless to everyone.
> 
> Also: &quot;&lt;cotton2&gt;there won't be a next vu coder!&quot;
> 
> Famous last words :p. Please write more useful comments.
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> It's his own rewrite project so nobody else has really to check whether the code is right or not or even when the code was implemented so i think
> so long as he knows where he implemented what the commit log should not matter...

### Revision 743

> FPS2BIOS.
> Small changes to makefile to enable code to compile out of the box. Fix to
> romdir.c to avoid uninitialised data being written to output.

### Revision 744

> nneeve fixed min/max FPU opcodes to be more precise when running in &quot;Full&quot; clamp
> mode.
> he also cleaned up some other stuff in iFPUd.cpp
> 

**[juniorth...](https://code.google.com/u/100518587609715333904/)**
> 
> somewhat with the last commits, the emulator doesn't start emulating, tried even with GSdx and ZeroGS and the same thing happens.
> Here a screen showing that.
> 
> http://img26.imageshack.us/img26/2648/ps2hang.jpg
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> make a thread in our forums for help the emu is working fine for me.
> 

**[juniorth...](https://code.google.com/u/100518587609715333904/)**
> 
> I think it started happening with r742 or r738 and up..because before it was working fine
> 

**[saku...](https://code.google.com/u/103038722609933226153/)**
> 
> that was EE sync hack's problem..
> 

**[juniorth...](https://code.google.com/u/100518587609715333904/)**
> 
> I figured out! The EE sync hacks seems to got broken,only with default cycles is working
> 

**[juniorth...](https://code.google.com/u/100518587609715333904/)**
> 
> lol we posted in the same moment ;P
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> Yeah I can confirm this. Pcsx2 break in BIOS loding from rev 739

### Revision 745

> Fixed the bug in r740 that broke speedhacks; and improved the PERF support a bit
> more using bitfields and more correct mode tests.
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Thanks! Ahh much better with speed hacks =P

### Revision 746

> More work on the PERF counters.  Counters now selectively count or don't count
> depending on mode (which should keep some games happier which might try and use
> them, if still not being totally accurate or correct).
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> 1 line-by-line comment
> 
> 
> 
> 
> /trunk/pcsx2/COP0.cpp &nbsp;
> r746 &nbsp;
> line 191:
> 
> 191: 			Console::Notice( &quot;COP0 - PCR0 Unsupported Update Event Mode = 0x%x\n\t(Nneeve says this should probably never happen!)&quot;, params cpuRegs.PERF.n.pccr.b.Event0 );
> 
> I don't think I ever said that, but whatever :P

### Revision 747

> Added option to control PCSX2 volume only with volume keys, instead of global
> windows volume.  Release shift, control, and alt on deactivate.  Fix for
> changing skip mode on alt-F4 (Accidentally removed the old fix for it in 0.9.5)
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Forgot to mention changes affect LilyPad only.  Also, volume control is Vista only.
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> nice feature!
> i hope spu2-x will get a volume booster too.
> The sound is sometimes too quiet.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> For most apps, default volume level is 100% and can't be increased.  As a result, I keep my system volume a little on the high side so I can turn down app volume to suit me.  Problem is most everything has to be turned down a little, but at least I can adjust everything to a level I like.

### Revision 748

> Minor PERF fixups -- moved the diagnostic msg to a less spamming-like area (on
> PCCR assignment, rather than on PCR update).

### Revision 749

> optimized some stuff, and implemented all EFU opcodes.
> note: most of the microVU EFU opcodes are implemented with completely different
> algorithms than zerorecs. this might prove to be more accurate, but i mainly did
> it to avoid using x87 FPU instructions (since i'm using mmx regs for storage).

### Revision 750

> implemented ERCPR (seems i forgot about it on my last update).

### Revision 751

> some tweaks based on some optimization tips jake found.
> the idea is that with SSE, doing operations that don't modify all the vectors
> can give false-dependencies, and in some situations prevent CPU's out-of-order
> execution (slows things down).
> so the solution is to only use stuff like &quot;movss&quot; when you need to preserve the
> upper 3 vectors, if not, its always better(faster) to use movaps.
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> asm optimizations are always good
> (on a side note ... funny how the many positive comments abruptly ended around the first normal change log^^)

### Revision 752

> Fixed a bug that caused pcsx2 to crash when loading/saving savestates using the
> &quot;other...&quot; menu option.
> 
> Added new command line options for running pcsx2 without a gui.  Using &quot;pcsx2
> [filename]&quot; where filename is the name of a cd image, will run the game.  use
> &quot;pcsx2 -nogui&quot; to boot whatever you have configured in your CDVD.  Use
> -bootmode=1 to enable the quick boot method (same as RunCD) .. default boots
> through the BIOS.  [untested feature!  please report if it's broken]
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> Thanks!
> 

**[MadRabbi...](https://code.google.com/u/115811952857174193111/)**
> 
> TNX! But, ESC Hack not working, fix it, please.

### Revision 753

> R3000air branch updates -- added Instruction disassembler and diagnostic info.
> (Merged all relevant trunk revisions.)

### Revision 754

> microVU recs: fixed a bug in LQ, and implemented LQI and LQD.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> question: Any particular reason you nuked the const modifiers on the various SIMD tables?

### Revision 755

> R3000air branch: Interpreter working nicely now booting games.  IT's (inredibly
> slow* but it's booting. :)

### Revision 756

> Linux: Bring in sync with recent changes. (as usual)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Too bad that usegui/nogui thing is only half done. :/
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Also for some reason I thought testrun stuff wasn't on Linux.  I guess you ended up adding it recently-ish?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> No, think it's been there for a while. Could be mistaken, but I'm sure I remember going over it in passing, and wondering if it even worked a number of times...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I think it might have a long long time ago (0.9.4) -- but even then it's usefulness was limited.  The most interesting options -- the PAD keyrepeater for example -- aren't implemented.  And without that there's not much point to automated running of games via batch.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Quite true. It probably was about time to rip it out.
> 
> I'd thought about revising the command line args for a while. I'd just never gotten around to it...

### Revision 757

> Linux: Fix Final Fantasy XII. (memcmp_mmx appeared to be freezing MMX and not
> thawing it, and it didn't freeze it in Windows.) Comment out some unused code.
> Remove some code I commented earlier. And consolidate some of the calls to
> FreezeXMMRegs/FreezeMMXRegs.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Looks like I deleted a semicolon in IopDma.cpp without noticing it. I'll take care of that next commit...

### Revision 758

> Should warn when can't write to config files.  Getting sick of repeated posts by
> the unwashed masses about this (Though also find it bizarre that Vista chooses
> to not allow an app to write to its own subdirectories).  Also, included VC 2005
> project now builds successfully as long as you have an svnrev.h.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Again, LilyPad only.  Really need to remember to add that to my logs.  Should be able to edit it, dangit.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> You can edit it!  But ... it wipes all the comments on googlecode, so it kinda sucks either way.
> 
> 
> Damned if you do, damned if you don't. -_-
> 

**[veaac.fd...](https://code.google.com/u/117997593689504906393/)**
> 
> I really like Vista's approach. They tried to clearly separate configuration from program data - like Linux and Unix based system. That forces all programs to have user specific configurations. All system wide settings should need administrative rights.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> All data in one place just seems insecure to me... I mean, does GTA III really need access to, say, your tax returns?  Storing everything in one place also completely negates the need for an uninstaller, other than to clean up shortcuts, which I think is a good thing, as a lot of installers leave random junk sitting around.
> 
> Also, there are legitimate reasons to have two versions of an app installed, or two copies of the same app, and want different settings for each.  Former not working could be blamed on the software developer, but latter I'd blame on Microsoft.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> It might not actually be a bad idea to move the ini files out of the pcsx2 directory.
> 
> For the wxwindows port, wxStandardPaths::GetUserDataDir returns
> 'C:\Documents and Settings\username\Application Data\appname'
> on Windows, which Vista would like, and
> 'Unix: ~/.appname'
> which some of the Linux people would like. And it's already possible to override that location on the command line, iirc...
> 
> The difficult part would be telling the plugins where to get the ini files from. Which is one reason why I've been wanting to have pcsx2 pass the plugins the ini file directory path...
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> I'd be happy with passing the plugins the ini directory.
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> 'C:\Documents and Settings\username\Application Data\appname'
> 
> i hate applications that store their ini files in a completely different directory than the executable file.
> cuz then i have to track it down, and its just annoying.
> 
> every app should have their ini file in the same directory as the executable file (or in a child folder) IMO...
> it makes things alot easier if you ever have to modify or delete it.
> 
> and yeah, pcsx2 should pass the ini directory to plugins.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Probably the best way to go is to let the user choose inside the program.
> 
> My only difficulty with that is where to store the location of the ini files...

### Revision 759

> Linux: memcpy_fast seems stable enough on Linux, so I'm removing the switch, and
> turning it on by default.

### Revision 760

> implemented some more opcodes...

### Revision 761

> Minor fixes to the IOP Interpeter and const prop regarding the SLTIU
> instruction.
> 
> Removed the rest of the references to the UseGui global boolean since it wasn't
> used anymore.

### Revision 762

> Some header work, get rid of some dead code, and rename PsxCommon.h.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> fatal frame is broken when take photo, 720 is ok.

### Revision 763

> R3000air branch: Interpreter is pretty much finished now (tho not extensively
> tested at this point).  Performance is roughly 15-25% better than the old IOP
> interpreter.  Additional feaures include:
> 
> * Support for branch instructions in the branch delay slot (known cases exist
> on the PS1, may not be an issue on PS2 tho)
> * Correct support for delay slot exception handling.
> * #define free, and lots easier to trace usingt he debugger.
> 
> (merged trunk revisions into branch)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I'll mention now (and probably later too) that this new IOP will not be backwards compatible with old savestates.  I took this opportunity to redo the iopRegs structure to have relevant info, and to remove some of the non-relevant stuff.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> good job :P
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Is it already implemented in the place of the old IOP ??
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> This is great can't wait it to be applyed in emu :P

### Revision 764

> pcsx2-wxgui: maintenence merging of trunk revisions into the brance (always a
> good idea to update branches after header file renames)

### Revision 765

> cleanup: moved 'software emulate mul' to gamefixes section since it seems to
> only be needed by 1 game.

### Revision 766

> Preliminary work on a new version of the plugin api. Not hooked up, and very
> subject to change. Mainly committed both for backup, and for other devs to mess
> with...
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> Oo multi tap support O_o pretty please with sugar on top
> alright after this unnecessary action can I please go to bed now?^^
> (just my way of saying cool could be nice)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Thanks.
> 
> It has potential, but right now, it's mainly the old API, broken out into more files, using EXPORT_C_ instead of CALLBACK.
> 
> I did make all the init functions pass the ini directory to the plugins, merge a few spu2 functions together, and change a few variable types. Other then that, though, I wanted a base in svn that we can build on.
> 
> I'd encourage any of the devs to play with these files, especially the ones maintaining plugins...
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> If PCSX2's still going to use PAD plugins instead of only SIO, you should rename PADinit, so pad plugins can maintain PSX emulator compatibility.
> 
> Also, might not be the best spot to ask...But how exactly are SIO plugins supposed to work?  Looking at SIO.h, looks like you get a u8 value indicating device type, to which you respond with a value indicating device exists or it doesn't, and port and slot are indicated by a register value.  How is this supposed to be handled by an SIO plugin?  Plugin has a different function for each port/device type it supports with its own SIOchangeSlotCB function?  So if supporting multi-taps and pads on ports 1 and 2, you'd need to 4 different functions?  Or do I have something wrong?
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> One other thing:  PADfreeze and SIOfreeze might be useful.  Pad mode and force feedback setting need to be recovered when loading a state, otherwise some games will give you a &quot;please plug in a pad&quot; screen for a few seconds, which can be annoying.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> @matt: go ahead and modify/comment the code itself as you see fit with regard you PADs and sio.  I think you know the subject better than most the rest of us.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That was pretty much the intention. I made the main changes that I could think of and then committed it so that everyone else could make changes. And I figured that the people actually working on plugins would be the best people to make changes to those particular apis.
> 
> And I'm in about the same boat as you are with sio. Wouldn't be suprised if the person who introduced it isn't currently on the team...
> 
> As far as compatability, I suppose we could rig something up. I just pretty much figured we'd lost compatability when I yanked all those useless void *pDsp's from the open statements.
> 
> I could potentally create a new call just for passing the ini location, though.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Actually, those void pDsp's weren't useless - they were used to pass the gs's Window handle to the pad plugin, which basically all Windows input APIs need.  A pad can just look for the topmost window for the current process, and pray to God (To Microsoft?) it's the GS, but that's not too robust unless you trust Windows to always put a window on top when it should, which I don't.  With MTGS, you can figure out which thread the Windows belong to, and compare that against which thread the pad is being initialized in, but that doesn't work in single threaded mode.
> 
> Other plugins can also use a Window to receive Windows events (Audio device state change, audio file finished playing, etc), though in practice, they haven't been doing this.  Best just to keep them around, I'd think.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> If it is actually being used, I suppose we should..
> 
> I'd looked at a bunch of plugins, and hadn't seen them used, but my focus had been on Linux plugins, naturally, and I hadn't really seen it being used.
> 
> I'll put it back, rename the variable to something more appropriate, and document it's use in the code, then. Besides PADFreeze, any other functions that you'd find useful, or information you'd find useful to be passed to the plugins?
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Nothing I can think of, though might want some standardized way of passing volume control keyboard input from the pad plugin to the SPU plugins.  No idea how Linux handles it, but on Windows, unless a process captures volume control input, modifying the volume control affects system wide volume.  This doesn't work all that well if you just want to affect PCSX2's volume and have music or something playing in the background.
> 
> Not sure if Jake is interested in implementing this on the SPU side of things.  Volume messages can already be passed to PCSX2 through the KeyEvent stuff, so only the SPU api would need to be modified.
> 
> Right now I use Vista's single process volume control stuff to do all this from the pad plugin, but it might be nice to do something more general that doesn't depend on using a single pad plugin and is cross-platform compatible, at least in theory.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Also, thought pDsp was already documented:
> 
> // s32  CALLBACK GSopen(void *pDsp, char *Title);
> 
> Opens the plugin, return 0 on success, else -1.
> The plugin must fill the 'pDsp' arg (32bit) that'll be
> passed to other plugins (*1), this is OS dependant (*2).
> 
> On Win32: pass a HWND value, ie:
> *(long*)pDsp = (long)GShwnd;
> On Linux: pass a Display value, ie:
> *(long*)pDsp = (long)display;
> 
> *1 Even if this value is passed to every plugin, this
> may not be used by the plugins.
> 
> *2 This could change anyways, ie. maybe you can code a
> GS/PAD plugin for a speacial library, so the pDsp
> will be a value that you need to communicate between
> them (if you need to do this).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Hmmm... Perhaps we could pass keyEvent to all the plugins, rather then just GS, as an extended function.
> 
> And I was thinking of in-code documentation, and documenting what it's currently being used for, as opposed to the theory of what it can be used for...
> 

**[RebelliousX](https://code.google.com/u/RebelliousX/)**
> 
> matt: hmm, I have some problems with pDsp, casting it normally like
> GShwnd = (HWND) *(long*)pDsp);
> 
> will suffice for pcsx2, but whenever I try/debug it for PSX Emus, it gives me
> expression can't be evaluated! although GShwnd points to the same address as pDsp but it says unused?? I even tried IsWindow IsBadPointer..
> 
> anyways for now I get the GShwnd using GetForegroundWindow() as soon as GS window created (it's temporary solution)
> 
> I tried a debug build of your plugin LilyPad, with SSSPSX emu, it doesn't work and when pressing ESC the emu crash!! I thought you might give it a look :)
> 
> arcum42: about plugin spec, I don't know if there is anyway to let plugins send messages to GS plugin to display them for specific time (like savestate slots changing), does GSprintf() do that! and how can other plugins use this function sorry for the noobish questions, I am not familiar with pcsx2 code :)
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Rebellious:  Sometimes pDsp is an HWND and not and HWND*.  Depends on the GS plugin.  I copied SSSXPad's solution to this.  (Use IsWindow on pDsp, and if it's not, it's an HWND*).  IsBadPointer should prevent a crash, but honestly, haven't played around with it much.  LilyPad works with epsxe and PCSX2, haven't tested it with PSXeven lately (Or whatever it's called), but it used to work with that, too.  I used to use GetForegroundWindow() as a backup, but no longer do so.
> 
> If you were running fullscreen and using the fullscreen escape hack, then the hack's the reason, particularly if you weren't using the SVN version.
> 
> It's actually PCSX2 itself that uses GSprintf(), not the pad plugin.  That's how ZeroGS displays plugin state changes, and how things should be handled.  My display saveslot number in window title thing is just a complete hack, and not really how things should be done.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Also, you might want to look at either SSXPad's or my PADinit() functions.  SSXPad's has less extra junk in it, so it probably a better choice.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Err...PADopen, rather.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> SSSPSX's crashes are due to what I'd call an SSSPSX bug.  I suspect it's not opening the plugins and subclassing the GS window in the same order it closes them and unsubclasses the GS window.  As a result, any pad plugin that subclasses the GS window (Only mine?) causes a crash.  Without source code, hard to be sure.  Works perfectly with epsxe and PSXEven, though, both with and without the fullscreen escape hack enabled.

### Revision 767

> Forgot two files.

### Revision 768

> forgot to commit this...

### Revision 769

> wx: Get the wx port to compile in Linux. (Note: will not actually run games at
> this stage.)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> wxWidgets has it's own text formatter you should use instead, called wxT().
> 
> I didn't think it would be an issue in Linux (it's needed in Windows when I enable Unicode, which I haven't bothered to do yet).  But yea, better off using wxT( &quot;Text!&quot; ) instead of _T  :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Also!  I plan to implement my new translator, which will take regular non-T strings always (as keys), which is the other reason I didn't add _T to everything.  Hrm.  I really didn't think Linux would need those _Ts since it compiles using UTF8 anyway.  Oh well. :(
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> I'm learning WxWidgets now..thanks for the pro code :P
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> @Jake:
> Yeah, it immediately started complaining about using const char*'s, where wxStrings should be. And I'd gotten the impression that _T and wxT were interchangable when reading the wx docs. I can change them, though.
> 
> Using wxBORDER_THEME instead of wxSIMPLE_BORDER was rather important, too. At least, if you think having a title bar and close box is important. :)
> 
> @ntcong.it: Keep in mind we're learning wx as we write this, so this may not be the best code in the world initially...

### Revision 770

> Further work on the block manager.
> 
> Grandia 2 is still broken but this is a little faster, less clear happy and
> &quot;impossible block clearing failures&quot; shouldn't occur any more.

### Revision 771

> Adjusted the backwards timing on GIF for intermediate transfers, this resolves
> issue101
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> hmm gonna make another small update to this, something ive done there i didnt realise before lol. stupid boolean..
> 

**[trigunflame](https://code.google.com/u/trigunflame/)**
> 
> Hopefully you got the dump to work? Was annoying to mess with I know. Regardless, gj.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> i think there was a modification made to savestates in a plugin, which caused it not to work for me (as i had older plugins) but i got it sorted

### Revision 772

> Fixed a slight error in my last commit, fixed a bug from another previous commit
> and put in rama's hack for FFX which was bugged from r604, i know why its
> happening, but how to solve it properly is the issue.

### Revision 773

> Disabled whole program optimization for dev builds, it really isn't needed for
> development builds, all it does is slows us down :P
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Yeh, good thing :)

### Revision 774

> Grandia 2 is playable again.  The old block manager was incorrectly clearing a
> block which didn't need clearing and thus masking this constprop bug.
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> so no more freezings after FMVs?
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> uh sorry, i meant Grandia 3 loll..
> 

**[crushtes...](https://code.google.com/u/113612106675295778459/)**
> 
> For no FMV freezes in G3 you have to use Gabest's CDVD plugin (maybe giga's will work too).
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> Thanks! hope that works.

### Revision 775

> wx: Add a logging dialog box, and a debug menu.

### Revision 776

> Realised that I probably broke MOVZ/N with my last commit and tried again.

### Revision 777

> Made a rough start to what will hopefully be helpful in the future with dma
> timing and control. So VIF1 (and MFIFO) now have a restructured layout, i have
> left old code in place for the moment just incase its all a waste of time :p
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> ee cycle hack was broken :(
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> Jak &amp; Daxter is playable now o_o
> no more crashes when collecting precursor orbs :p
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> The EE cycle hack? can you check other revisions please, i dont think this should effect that at all
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> Older savestats don't work anymore,it gives me:
> Error: Out of Memory
> Not like before with error in the console,and the problem is on exactly this version(on 776 is ok)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> yeh old savestates will no longer work :P

### Revision 778

> Made constant register saving more simple and certain.  Grandia 2 is probably
> the only game that this would've fixed, but maybe there are others.

### Revision 779

> Plugin APIs:  Restored pDsp, renamed to pDisplay for clarity (Though arcum42's
> right and about needing documentation).  Renamed PADinit for psx emulator
> compatibility.  Played around a bit with SIO api, thinking for simplicity best
> to just use one plugin of each type (SIO PAD/MTAP, remote, and memcard.  Could
> even be separate types, but no real need for it).  Added PADFreeze() and its
> friend SIOFreeze().
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Oh yea...  Also modified PADinit to not have a &quot;flags&quot; entry, so only one pad plugin can be active at a time.  Multiple pad plugins has never really worked, and basically just been a nuisance in terms of additional support requests.
> 

**[RebelliousX](https://code.google.com/u/RebelliousX/)**
> 
> agree, but if pad plugin can be selected either as pad1 or pad2, so would it be the emu is responsible to check if both selected or what?
> 
> btw: I suggest to pass &quot;char *configPath&quot; as constant, plugins should never change the working/config path, that will lead to problems if it happened to other plugins and the emu.

### Revision 780

> Plugin APIs: Corrected a few things that got missed when I committed initially.
> Moved the ini path passing to a separate function. Restored a few functions I'd
> deleted, and depreciated them instead.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Is there a need for each plugin type to have its own *configpath function?  Could just have PS2Econfigpath() or something, and just call it in or immediately after every call to SysLoadLibrary() for all plugin types.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Not really. I was just following the established convention, but it could easily be moved out, and that might be a bit cleaner...
> 

**[RebelliousX](https://code.google.com/u/RebelliousX/)**
> 
> I think there is a typo in GSApi.h, SGSconfigpath instead of GSconfigpath :p

### Revision 781

> The joys of unrestrained find/replace. :(

### Revision 782

> Rewrite immediate jumps from the block manager instead of having dispatchers to
> do this at execution time.
> 
> Should be a tad faster.

### Revision 783

> Fixed a problem around the VU clip code, introduced in r659. GoW and Persona
> (and more) now work without a gamefix.
> 
> I'll remove the gamefix if there is no problem.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> All problematic games I had are fixed by this :)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> well done :)

### Revision 784

> Removed a VU Clip gamefix.

### Revision 785

> Forgot this.

### Revision 786

> LilyPad:  Removed &quot;Axis&quot; binding buttons.  Try to autodetect full axis bindings
> instead, also a dropdown in case that fails.  Experimental, untested PADFreeze()
> implemented.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Fixed a bug with full axis binding, too...  Since no one has mentioned it, and it's been around since 0.9.5, guess not a whole lot of people need/care about it, anyways.

### Revision 787

> Linux: Bring the gamefixes dialog up to date.

### Revision 788

> Plugin APIs:  Now that I've figured out how multitaps work, fixed SIO API so it
> can theoretically actually work.
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> Oo you probably don't know how much this means to me oO
> thank you
> 

**[valles...](https://code.google.com/u/100988391440105793436/)**
> 
> To make the speed limit disable (with tab) more useful, it would be nice to make the GS api able to disable/enable vsync anytime. That way games could be played normally without tearing, and sped up using tab, disabling vsync only then.
> 
> Just a thought.
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> I thought vsync is broken and atm only halves the fps
> 

**[valles...](https://code.google.com/u/100988391440105793436/)**
> 
> @kabooz:
> 
> When that does happen, it's usually gfx card drivers being broken. I've seen it with other apps/games on two of my old nvidias.
> 
> Sync to vblank works fine for me with hw/sw and dx9/dx10, with gsdx.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Vsync works here, but it instantly halves fps on any short stutter.
> So except your game usually runs 80fps minimum, it will be annoying :p

### Revision 789

> Plugin APIs: Added the changes in r788 to PluginCallbacks.h. Changed the config
> path function to be one of the general functions, not plugin specific, and it
> now passes the whole pcsx2 config, not just the ini path. I can see all sorts of
> uses for that...
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Is a dependency on PCSX2 like that really a good idea?  I know there aren't exactly a whole lot of other PS2 emulators out there that might want to share plugins, but still...
> 
> Also, should Pcsx2 continue to support pad plugins once I have SIO working?  I'm planning on writing a very simple SIO wrapper than can be added to any existing pad plugin to convert it to an SIO plugin.  Only real advantage of SIO plugins for pads is that they support multitaps, though I suppose we could just update the pad plugin spec to support multitaps instead of implementing SIO, and make multitaps be handled internally by PCSX2 (Requires like 10-15 lines of code, at least for my test game.  Bunch of values don't seem to be used by it, so I can't play with them).
> 
> Just need to add a PADsetSlot function or something.  Might be simplest to go that route, actually...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That's a point. Maybe I'll make it an alternate function, and leave it up to the plugin developer to choose.
> 
> I could go either route, as far as the plugin spec goes. The latter might be easier, as we wouldn't have to update every pad plugin in existance.
> 
> OTOH, I'm perfectly willing to take that SIO wrapper, and apply it to ZeroPad, and if gabest applies it to his pad plugin, we have most of the bases covered. (Except for SSSPSXPad, anyways...)

### Revision 790

> LilyPad:  Fixed some binding stuff that some incompetant person broke in his
> last release.  PADfreeze fixed so should work when called twice (Once for pad 1,
> once for pad 2).
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Just to be clear...  The aforementioned person is myself.

### Revision 791

> Save States:  Added PADfreeze calls to PCSX2, though they're currently only
> implemented by LilyPad.  Also fixed a bug where a save state would failed to
> load when the last plugin's freeze function actually saved something.  Minor
> changes to new plugin API as well.
> 
> Because of a convenient bug in load state function, older save states with no
> saved pad info should still work.  Don't blame me if they don't, though.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Combined with the LilyPad update, this will get rid of the &quot;You need a DS2 plugged in, damn you!&quot; messages in FF12 and other games when you load state too soon.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Looks like this breaks savestate loading with PadSSSPSX, since it has its own PADfreeze function for some reason.  Can't find any reference to anything actually using it, and it's not open source, and there's no documentation on it...Hmm....
> 

**[guhun...](https://code.google.com/u/106354323385788349758/)**
> 
> Really I cannot load from new revision's save state from any pad plugins from recent revisions. Load from old revision's save state work fine though (before r791). But from new revision save state I got hang (Trace back into Lily.dll).
> 
> Unhandled exception at 0x0db7ad8a (LilyPad.dll) in pcsx2.exe: 0xC0000005: Access violation reading location 0x00000004.
> 
> And yes PadSSSPSX cannot even save (pcsx2 close its self), but it can load old revision's save state.
> 
> Game: FFX and FFX-2
> 
> Try on r791, r794 and r797.
> I hope this help.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> I can't reproduce the crash - save states work fine for me with LilyPad (latest and the one released in the SVN plugin update, which was 694).  Works with SSSPSX 1.6.0 (It's on the SVN, though it doesn't automatically compile), too.  Only thing I've tried that it does not work with is SSSPSX 1.7.0.  You are using LilyPad for *BOTH* pad 1 and pad 2, right?  If you use SSPSX 1.7.0 for either pad, it will crash.
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> The freeze call in padssspsx is just a ret, no one pops the arguments off the stack there.
> 
> But I also cannot use save states, pcsx2 just crashes upon reload, going to debug it.
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> Found it :P

### Revision 792

> implemented all vu lower instructions (second pass).
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> All? and what about lines 599-606^_^ in microVU_Lower.inl
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> those are branches, they're handled differently.
> i can't implement them till later on :p
> 

**[blackclaw](https://code.google.com/u/blackclaw@gmx.de/)**
> 
> Nice one
> 
> btw ... are you sure you want to keep line 878 like it is now ?
> The domain seems kinda dead and sold ...
> 

**[blackclaw](https://code.google.com/u/blackclaw@gmx.de/)**
> 
> mehh line 878 in microVU_Lower.inl
> 
> forgot that ^^
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> Why do you avoid SET** in FCOR and not in FCAND and F*EQ? You can do something similar in both.
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> FCOR only sets VI to 1 if the result is all 1's.
> that's why i can do the trick to avoid set**
> the same trick won't work for FCAND and FCEQ.
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> FCAND :
> 
> AND r, imm
> SUB r, 1
> SHR r, 31
> 
> FCEQ, FSEQ, FMEQ :
> 
> XOR r, whatever
> SUB r, 1
> SHR r, 31
> 
> there :P
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> the one for FCAND you posted gets the reverse of the result we want.
> so it work work unless i add a few more instructions:
> AND r, imm
> SUB r, 1
> SHR r, 31
> NOT r
> AND r, 1
> 
> that might be more expensive than using set**, i'm not sure.
> 
> but that trick of subtracting 1 seems to work nicely for the F*EQ opcodes, i didn't think of that :p
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> Whoops, yeah.
> 
> FCAND:
> 
> AND r, imm
> ADD r, 0xffffff
> SHR r, 24
> 
> that would also work.
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> hmm yeah that works :D
> i had thought about that trick before, but initially i thought it wouldn't work for all possible values, but after reviewing it again, it does seem to work :P

### Revision 793

> Looks like the new PCR/TIMR code wasn't called correctly in recMFC0.
> This broke Fatal Frame (yes, again..).
> Thanks to Nneeve for finding and fixing it so fast :)
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> I don't know what should to say, rama :P
> nice work !!
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> but the ee cycle hack still was broken for FF
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Use intc_stat hack then.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yeah, looks like an oops.  I deleted some code by accident.

### Revision 794

> LilyPad:  Lots of new code that (ideally) makes absolutely no difference.  And a
> fix for saving rumble settings in PADfreeze.

### Revision 795

> seems i had misunderstood ACC's pipeline rules.
> turns out there only needs to be 1 instance of it, so i had to fix all opcodes
> that use ACC.

### Revision 796

> LilyPad: Couple GUI fixes and cleanups, with intention of releasing soon.  Added
> mysteriously missing check for binding same control on different pads, fixed
> rearranged pad type stuff.

### Revision 797

> work in progress stuff...

### Revision 798

> Disabled global optimization properly, and enabled Incremental Link, on devel
> builds.  Minor code changes compile fairly instantly now. ;)  I'll make some
> property sheets for enabled/disabled LTCG/WPO in the future.
> 
> Added a new Threading class: ScopedLock.  Used as an automatic unlocking mutex
> (safe for use with C++ exceptions, and cleaner/simpler code too).  It works like
> C#'s &quot;using&quot; and &quot;lock&quot; directives, for those familiar with that.
> 
> Optimized the AtomicExchange implementations for MSVC.

### Revision 799

> LilyPad: fix0red the save state reload crash (memset overflow randomly null'ed
> the global dm variable and other things).
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Erm...Oops.
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> Tyvm, i was wondering whether to report this or not.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> federelli:  In general, best to report something that significant if it's not getting fixed quickly, IMHO, especially when the author of the buggy code (me) can't reproduce the issue and if you know what you're doing and speak articulate english.  No offense to those who don't, but someone who can tell you exactly what problem they're running into, making it clear he knows what he's doing quickly, really helps quash these things quickly.
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> Indeed, but you guys keep a clean issues list, unlike Dolphin project, and i wouldn't like to see it cluttered with stuff that is likely to be fixed due to the obviousness of the issue. Will report more often from now on though!

### Revision 800

> Emitter: encode negative 8 bit immediates for some instructions and EAX forms
> for MOV

### Revision 801

> more W.I.P. stuff..
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Just because I love to nitpick irrelevant things:
> 
> #define writeQ		((mVUinfo &amp; (1&lt;&lt;5)) &gt;&gt; 5)
> 
> .. is generally compiled more efficiently when written as:
> 
> #define writeQ		((mVUinfo &gt;&gt; 5) &amp; 1)
> 
> (compiler uses an 8-bit immediate instead of a 32 bit one)
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> yeah i should have used the latter method you mentioned.
> most those macros were copy+pasted, so i didn't really pay attention to efficiently, but rather if i got the shift-values correct.
> 
> i'll probably fix it on my next commit :p
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> eh, i meant 'efficiency' :p

### Revision 802

> LilyPad:  Minor GUI rearrangements and attempts to beautify.  Relabeled &quot;Hacks&quot;
> that aren't really all that hackish.  To be released as 0.9.11.

### Revision 803

> xpad: repaired broken keyboard event forwarding to pcsx2

### Revision 804

> Improved CDVD seek timing; should speed up some games that had abnorally long
> load times -- hopefully without breaking other games. (testing needed)
> 
> Fixed a condition in the INTC hack that could cause it to hang in rare
> occasions.
> 

**[christophezeitouny](https://code.google.com/u/christophezeitouny@gmail.com/)**
> 
> yay!! gonna test &quot;Test Drive: Unlimited&quot;, &quot;Street Racing Syndicate&quot; and &quot;Need For Speed Carbon&quot;. Will report in later :)
> 

**[christophezeitouny](https://code.google.com/u/christophezeitouny@gmail.com/)**
> 
> ok i tested TDU, it's the same...not a single thing has changed...still runs at 50FPS (PAL) while it actually displays 1 frames per minute. (GPU usage is at 3% and CPU usage is at 62% . i have a core 2 duo P8400 at 2.26GHz and an ATi HD3470)
> As for Need for speed carbon, it starts to slow down on the &quot;Loading&quot; screen (just like it did before), but now it's causing the emu to stop on a Tlb miss. (dunno when this started happening. Haven't tested anything for at least a month).
> Still haven't tested street racing syndicate tho.
> hope that helped a bit. And if anyone needs some dumps, just let me know :)
> 

**[muhi...](https://code.google.com/u/113534502815839409520/)**
> 
> There is a typo in CDVD.cpp
> static const uint Cdvd_FastSeek_Cycles = (PSXCLK*30) / 1000;		// average number of cycles per fastseek (37ms)
> may be should be
> static const uint Cdvd_FastSeek_Cycles = (PSXCLK*37) / 1000;		// average number of cycles per fastseek (37ms)
> or
> static const uint Cdvd_FastSeek_Cycles = (PSXCLK*30) / 1000;		// average number of cycles per fastseek (30ms)

### Revision 805

> Fixed a bug in the vtlb constprop support (stores weren't using the right
> macro).
> 
> Reduced the BIOS rom warnings from gaudy red text and stars to simple yellow
> warnings (since they really don't matter).
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Gah I keep saying stores, but it was actually Loads. &gt;_&lt;

### Revision 806

> R3000air: Revamped the interpreter's setup to use some nifty virtualized
> functions for super-compact and clean interpretation + constprop + optimization
> info tracking.  And, oddly enough, using virtual functions yielded a speed
> increase.
> 
> (merged trunk revisions to current)

### Revision 807

> Removed unnecessary rs flushes for loads and stores

### Revision 808

> Save a few bytes on const flushing using 5 byte eax movs for 0 and -1 instead of
> 10 byte immediate movs.

### Revision 809

> Minor optimizations to vssprintf.

### Revision 810

> R3000air:
> * Added support for the R3000A's DIV unit (runs mult/div instructions parallel
> to other instructions)
> * Moved Instruction Implementations into .inl files and added some forceinline
> directives (15% speedup, thanks to MSVC's global optimizations being bigtime
> fail still, when it comes to class member functions).
> * Improved the disasm diagnostic, both in terms of speed and output quality --
> tho it's still incredibly slow.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> For those keeping score:
> 
> I'm up to 95 fps in Disgaea's menu .. original IOP interps were ~65 fps (tested by specially enabling the IOP interpreter with the EErec).
> 
> The latest speedup came because I implemented pipeline perfect cycle timing for the R3000's DIV unit, which as it turns out, is almost never used in parallel by the IOP kernel code (so it generates tons of 35 cycle stalls, which cut down on the instruction throughput considerably).
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Oh and for the record, I get 154 fps when using the current IOPrec, so the interps are still plenty slow in comparison to that, obviously.  (however my experimental Threaded IOP Interpreter got about 147 fps ;)
> 

**[kenzozus...](https://code.google.com/u/106080313852194205840/)**
> 
> Compiled error.
> 1&gt;..\..\SaveState.cpp(143) : error C2065: 'PAD1freeze' : undeclared identifier
> 1&gt;..\..\SaveState.cpp(144) : error C2065: 'PAD2freeze' : undeclared identifier
> 1&gt;..\..\Plugins.cpp(74) : error C2146: syntax error : missing ';' before identifier 'PAD1freeze'
> 1&gt;..\..\Plugins.cpp(74) : error C4430: missing type specifier - int assumed. Note: C++ does not support default-int
> 1&gt;..\..\Plugins.cpp(74) : error C4430: missing type specifier - int assumed. Note: C++ does not support default-int
> 1&gt;..\..\Plugins.cpp(91) : error C2146: syntax error : missing ';' before identifier 'PAD2freeze'
> 1&gt;..\..\Plugins.cpp(91) : error C4430: missing type specifier - int assumed. Note: C++ does not support default-int
> 1&gt;..\..\Plugins.cpp(91) : error C2086: 'int _PADfreeze' : redefinition
> 1&gt;        ..\..\Plugins.cpp(74) : see declaration of '_PADfreeze'
> 1&gt;..\..\Plugins.cpp(91) : error C4430: missing type specifier - int assumed. Note: C++ does not support default-int
> 1&gt;..\..\Plugins.cpp(358) : error C2146: syntax error : missing ')' before identifier 'SysLoadSym'
> 1&gt;..\..\Plugins.cpp(358) : error C2059: syntax error : ')'
> 1&gt;..\..\Plugins.cpp(391) : error C2146: syntax error : missing ')' before identifier 'SysLoadSym'
> 1&gt;..\..\Plugins.cpp(391) : error C2059: syntax error : ')'
> 1&gt;..\..\x86\iFPUd.cpp(394) : error C2065: 'CHECK_FPUMULHACK' : undeclared identifier
> 1&gt;..\..\x86\iFPU.cpp(656) : error C2065: 'CHECK_FPUMULHACK' : undeclared identifier
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Kenz: You must manually do Svn update your /Common and /3rdparty folders, if using the r3000air branch.  That will fix your errors.

### Revision 811

> pcsx2: got rid of the compile warning.
> microVU: minor changes/cleanup.

### Revision 812

> Added a BastTaskThread class to the threading tools.

### Revision 813

> Implemented more correct support for the IOP's &quot;isc bit&quot; (bit 16 on the COP0
> status register), which in turn allowed me to simpify some of the IOP's memory
> access and paging logic.

### Revision 814

> More changes to the IOP's memory model.  Some of these are experimental and
> might cause problems (needs testing).  Quick rundown:
> 
> * The R3000 does not have a TLB, and has no valid addresses mapped above page
> 0x2000 in physical memory [lower 512M].  Thus all addresses can have the top 6
> bits masked off and still retain full validity.  For example, address 0xbfc0 is
> simply a mirror of physical address 0x1fc0.  Technically speaking, a full
> emulation of the IOP memory model would raise bus error exceptions for accesses
> between 0x2000 to 0x8000 segments (instead of treating them as mirrors of the
> lower 0x2000 segment), but buss errors are generally fatal (unrecoverable)
> program errors that would never happen within the context of game emulation.
> 
> * The IOP's SIF register space is only 256 bytes, and then mirrored repeatedly
> through it's 64k page at 0x1d00.

### Revision 815

> Major overhaul of the savestate system!
> 
> Since backwards compat of savestates got totally broken a few revisions ago
> anyway, I decided to take this opportunity to revamp the savestate system with
> some significant cleanups (yes it loses all backward compat once again).
> Improvements include:
> 
> * Reduced state size by removing some unneeded data (faster saves now too!)
> * Added string tags to varios &quot;sections&quot; of the states to assist in
> troubleshooting and retaining savestate compat in future versions.
> * Better error handling and fewer memory leaks.
> * Removed some unused/obsolete data from psxRegs, Counters, and psxCounters
> structures.
> * Removed all old savestate versioning code, since none of the old versions are
> supported anymore anyways.
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> Woot, no longer 5-10second pauses when saving :D. A good milestone's been reached today, grats.
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> does(/should) this solve the IPU issues with savestates?

### Revision 816

> LilyPad:  Svn release builds now have svn numbers, some configuration
> load/save/populate code cleanup.  Two additional checkboxes that at the moment
> do absolutely nothing useful, so don't get too excited, probably be quite a
> while before I get around to hooking everything up...

### Revision 817

> A few very minor comment cleanups; getting all my code branches in sync for when
> I hit the road today.

### Revision 818

> Linux: Fix a minor breakage in the gui code I just noticed...

### Revision 819

> Fix for some random slowdown introduced in 815 (bad cacheline coloring caused a
> random 30% speed drop when not using speedhacks) &gt;_&lt;
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> I can't compile pcsx2.I get error message:
> ..\..\vtlb.cpp(53) : error C2086: 'vtlb_private::MapData vtlb_private::vtlbdata' : redefinition
> c:\documents and settings\VSUB\my documents\visual studio 2008\projects\pcsx2\vtlb.h(89) : see declaration of 'vtlb_private::vtlbdata'
> 
> The problem is in this rev. not in any other(811-819) and I've tried to rebuild pcsx2 including pthreads and zlib.Everything is up to 819
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> Sorry,ignore my post...after I reinstall my windows I forget to add the common folder back to my update program(the common folder was rev 798)

### Revision 820

> Linux: Make some of the assembly look a bit better. Change the
> PCSX2_ALIGNED_EXTERN defs a bit.

### Revision 821

> wxgui branch: Full merge of trunk into the new wxgui, including a revision from
> way long ago that somehow got missed (when I renamed Windows folders in some
> plugin dirs)

### Revision 822

> Nneeve worked a bit on our lovely floating point cpu's (mis)ability to do rsqrt
> the way the ps2 does.
> Should be better now ;)

### Revision 823

> Get rid of some duplicated code in cpuException...

### Revision 824

> LilyPad:  Fixed PADfreeze bug.  Also some stuff that shouldn't do much yet.
> 

**[RebelliousX](https://code.google.com/u/RebelliousX/)**
> 
> what's the purpose of PADfreeze anyways..?? can you enlight me.. is it saving PAD mode and state or what?? without this function seems I can't resume execution when I pause the game..
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Just saves the state of the pads.  When you're configured for both pad 1 and pad 2, it's called twice with different arguments.  Just look at SaveState::FreezeAll(), memSavingState::FreezePlugin() and memLoadingState::FreezePlugin() in SaveState.cpp.  Or LilyPad's implementation of PADfreeze(), though LilyPad's a bit of a mess.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> *Twice with the same arguments, rather.  Called with different arguments for loading/saving/determining how much memory you need.
> 

**[RebelliousX](https://code.google.com/u/RebelliousX/)**
> 
> Thanx alot, didn't notice since I debug with earlier revision builds..

### Revision 825

> microVU: implemented first pass for upper instructions.

### Revision 826

> GSdx: a few games should be sharper (example: persona 4, guitar hero), blurring
> effect done inside the output merger is overridden when detectable, hope nothing
> got broken by it.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> This is a nice fix. Agreed, Persona4 just looked like crap with the blurring.
> You couldn't make out anything really, even at highest render targets :p
> 

**[Seinfeld...](https://code.google.com/u/114149533950301482491/)**
> 
> Does this remove blurring effect of FFX?
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> If you mean the blur in battles then no, that's a different thing.
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> Excellent, there's lots of games I've tried that have the same issue like Persona 4 that looks blurry and refuse to look great whatever internal res I set.
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> Would be great to list titles that improved, or did not improve, those I could examine further.
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> I think God of war 1 is a little sharper.
> Can't test God of war2 because of the Green screen when using hardware acceleration. (like God of war 1 used to have some month or if not a year ago.
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> isn't it possible to remove the blur completely or just shift everything to center that pixel for pixel is correctly displayed?
> hope you know what i mean
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> I'm not sure what you are referring now, ffx?
> 

**[beenn1...](https://code.google.com/u/115994261198931596030/)**
> 
> nice work! gabest
> but this don't work on blurring
> effect of dragon quest V ,check it out if you can
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> @ gabest
> no, i mean games like god of war, jak1, GT4, etc...  they are also blurred
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> ok, going to check dq4, gow, gt4, I have those
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> - gow was similar to persona4, just shifted the other source
> - dq5 also used the output merger for blurring, just a bit different
> - gt4 does not seem to do anything suspicious there

### Revision 827

> Linux/SPU2-X: A bit more work on the Linux port of SPU2-X.

### Revision 828

> 2 more things by Nneeve. Let's see:
> A few changes to the full fpu mode, so it behaves as erratical as the ps2 fpu.
> And a fix for a MMI opdcode.

### Revision 829

> Buildsystem improvements - Added two new property sheets for Incremental Linking
> and Global Linking.  Incremental Linking is fast and allows for Edit and
> Continue debugging (debug/devel builds), Global Linking is for Release builds.
> 
> Applied new property sheets to Pcsx2, SPU2-X, ZeroStuff, and NULLs.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Not sure if having Edit and Continue enabled is worthwhile or not.  I've never had much success with it in the past.  But I don't think it really hurts compilation times either, so I guess it's not a loss either way.
> 

**[valles...](https://code.google.com/u/100988391440105793436/)**
> 
> Stuff now fails complaining /Ox and /ZI can't be enabled at the same time.
> 
> Lowering them to /Zi fixes that, but it's the same as reverting this.
> 
> Lowering optimization would also fix it, but it'd make devel slower, which isn't desirable.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Ok, I'll set it up so that Edit and Continue is disabled by default.  I don't think it's a very useful feature anyway.

### Revision 830

> microVU: implemented CLIP instruction + minor changes...

### Revision 831

> microVU: moved stuff around, and implemented some other stuff... also added the
> file microVU_Analyze.inl to project.

### Revision 832

> Linux: Fix up console logging so it both doesn't insert newlines every time the
> color is changed, and doesn't log the color change codes in logs, as unless you
> are using a console based text editor, it's harder to read.

### Revision 833

> Linux: All right, this will have to be fixed properly at some point, but hack in
> a printf so that Linux users can at least see the exact exception games crash on
> if they crash (Though it won't get logged at the moment).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And, yes, there's a reason why I'm not using 'Console::Whatever' here.
> 
> And I have tried to catch the exceptions; I'm just having no luck with it.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Chances are if the esp or ebp registers aren't holding the right info (and I think we use one or both int he current recs, which is bad) then the exception stack unwind could fail depending on how the compiler implements SEH exceptions.  The current recs fail to preserve either of those registers.  Someday that will be resolved I hope. :/
> 
> In any case, my idea for SEH exceptions for instruction-perfect error handling from the recs won't work in its current form.  I neglected the impact of register alloc and const reg flushing, meaning that when an exception is thrown, the register state in cpuRegs is not current.  There are two ways to go about fixing that, but neither is especially neat or easy.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Sounds messy.
> 
> The printf statement I put in will work for now, I suppose. I noticed it because I was looking closer into why Star Ocean's unplayable on Linux.
> 
> The last warning before crashing was:
> terminate called after throwing an instance of 'R5900Exception::TLBMiss'
> 
> and was never displaying:
> (EE) Tlb Miss, addr=0x33eb3434 [load]Aborted
> 
> Which it should have been. Of course, one could argue that it shouldn't be displaying that either, but at least it's more informative... :)

### Revision 834

> GSdx:
> - more thorough blur detection
> - makesnapshot delayed until the next vsync (so shift+f8 won't crash randomly)
> 
> xpad:
> - fixed &quot; Issue 38 : Bad performance with Xpad&quot;
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> wow it auto-linked the bug report page :D
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, that's one of the cool things google code does for you. It links to issues and revisions.
> 
> Though it doesn't check to make sure the link actually works. It will quite happily link to invalid revision numbers, in my experiance.
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> Thanks a lot again for the nice fixes gabest.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Does this changes only for SW? Thanks anyway
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> God of war blur is gone now :)
> Would hbe great if God of war 2 green screen be gone too :)
> Nice job.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> the revison number is still 826.
> and what's the difference between 826 and 826m ?
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> m means there may be changes to that revision not checked in yet
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> I re download the gsdx code and compile again, the m seems related thread safe opitimize (some scene increase 10fps).
> and the revision number is cerrect :P
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> The white fog in GOW is fixed ??!?! Wow ! Great job! If you fix the green screen in Gow2 you're a GOD! Thanks Gabest !
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Its not the white fog that is fixed. The game is just less blurry. (It look sharper.)
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> Will try with Gran Turismo 4, for some reason in previous revs the higher the internal res, the blurrier the game became, i'll try this rev tonite.

### Revision 835

> - Various fixes to MMI and more changes to opcodes to mimic ps2 behavior, thanks
> to Nneeve.
> - Brought back a gamefix for Persona games. They still have missing geometry
> without it (VU clip flag problem)

### Revision 836

> microVU: backing up current code, going to have to rethink some things :/
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> looking for the best solution, don't implement it so quick temper
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Look for worst solution, implement it with a quick temper.
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> lol

### Revision 837

> wxNewGui: Cleanups of the Logging dialog layout (yet unfinished).. added some
> helper functions for common dialog layout stuff.  Still learning my way around
> wx. :/

### Revision 838

> LilyPad:  Loading savestates made with other pad plugins should work a bit
> better.
> Attempt to fix keyboard input sometimes not working until window is
> unfocused/refocused.  Happened to me once (And only once), when I was
> experimenting with disabling read input in GS thread.  There are a number of
> potential causes of this, and I've added workarounds for several of them.
> Slightly updated code to determine when to update pad state - added both a
> timer, so read state less when fast forwarding, and Multitap support (to that
> particular chunk of code).
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Just to be completely clear, Multitap is not yet actually working.  Change refers to the particular chunk of code that determines when to read the state of controls, which now works with my extra Multitap stuff, which isn't fully hooked up yet.  This just prevents me from reading the state of all controllers each time the state of any of the 4 multitap pads is read, when reading pad state in GS thread is disabled (When it's enabled, there's no problem, even with the old code).
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> &quot;Attempt to fix keyboard input sometimes not working until window is
> unfocused/refocused.&quot;
> Oh, at last :P

### Revision 839

> LilyPad:  Fixed logging bug, log slightly more data.

### Revision 840

> GSdx: disabled blurring can be re-enabled in the settings or with the END key,
> the image shifting is corrected back to 1 pixel even if the internal rendering
> resolution is upscaled.
> 

**[andreabo...](https://code.google.com/u/104155387423468329075/)**
> 
> is possible to implement something like postprocessing on-off with a key ingame?
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> It's disabled because it does not work, not because slow :P
> 

**[andreabo...](https://code.google.com/u/104155387423468329075/)**
> 
> :) i didn't say it was for slowness.
> beacuse of some games works better without but we have to manually find them and tell the CRC to you.
> it was a curiosity to know if it is tecnically possible.
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> I've just noticed that DirectX March 2009 is out...
> &lt;a href=&quot;http://www.microsoft.com/downloads/details.aspx?displaylang=en&amp;FamilyID=24a541d6-0486-4453-8641-1eee9e21b282&quot;&gt;DirectX SDK&lt;/a&gt;
> &lt;a href=&quot;http://www.microsoft.com/downloads/details.aspx?displaylang=en&amp;FamilyID=0cf368e5-5ce1-4032-a207-c693d210f616&quot;&gt;DirectX Runtimes&lt;/a&gt;
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> Oups, I thought it can handle HTML... Sorry...
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> cool, let's see what's new in dx11
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> Well, if there is no crc added yet then there is no drawing skipped, you won't miss the garbage appearing on screen.
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> I think only one thing will interest you - COMPUTE SHADER!!! Yeah!!!
> Can't wait when it will happen... I'll buy new PC when DX11 hardware will be available for reasonable price...
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> Compute shaders should run on dx10 cards with limited blocks or something, but november's sdk was a bit unfinished to try even with the reference rasterizer, documentation was sparse too.
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> I don't understand what's up with GT4's car selection, it looks better in native res than 2048x2048 (looks uber blurry).
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> Looks awesome in 4096x4096 tho :P.

### Revision 841

> GSdx: persona 4 character shadow error fixed, might break other things (hope it
> doesn't :P)
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> This is great.. One of the more annoying bugs down :)
> 

**[beenn1...](https://code.google.com/u/115994261198931596030/)**
> 
> is &quot;shadow error &quot; mean those rainbow floor texture?
> 

**[chuuey](https://code.google.com/u/chuuey@gmail.com/)**
> 
> nice work :)
> 

**[crushtes...](https://code.google.com/u/113612106675295778459/)**
> 
> Wow! I thought this would never be fixed :P
> 

**[alfre...](https://code.google.com/u/110691038924677600683/)**
> 
> You are te best, thank you!!!.
> 
> PD: I do not want to be thankless, but you can watch the ICO error in Hardware? Thanks
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> This is great Gabest. Thanks a lot for improving the hardware part of GSdx again. Just wanna report a tiny bug. The shadows under the characters in Dragon Quest 8 are missing. No big deal. Anyway, just reporting, nevermind. Thanks man.
> 

**[archer.mac](https://code.google.com/u/archer.mac@gmail.com/)**
> 
> Looks like that last post of mine about the rainbow floor caught your eye? :D Excelent work!
> Persona 3 had the same floor issue and it's gone now too!
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> awesome!
> i was waiting for the day the persona 3 rainbow floor bug would be fixed :D
> 

**[fnh800](https://code.google.com/u/fnh800@gmail.com/)**
> 
> great fix, now I can play persona 3 without any problems :) Thanks 	 gabest.
> 

**[Seinfeld...](https://code.google.com/u/114149533950301482491/)**
> 
> it doesn't happen anymore but i am getting missing floor textures on Persona 3 FES, software or hardware doesn't matter dx9 or dx10 ether.
> 

**[archer.mac](https://code.google.com/u/archer.mac@gmail.com/)**
> 
> P3FES here works like a charm (but still,noticeably better in DX10 over DX9! dx9 cuts off some textures a bit like the old gsdx in dx9 did too) with no &quot;missing floor&quot;,latest pcsx2 build.I tried it all over town and tartarus,I'm guessing SPS?There is a gamefix for it but I didn't encounter any in P3FES even when it's off,only in P4.
> 

**[Seinfeld...](https://code.google.com/u/114149533950301482491/)**
> 
> Found the problem it needs the VU Clip Hack the same for God of War.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Dunno if its this revision, but the annoying ghosting in digital devil saga is fixed :)

### Revision 842

> Linux: A little bit of catchup with Windows; Add the VU Clip hack back in for
> Persona.

### Revision 843

> Replaced more SysPrintf's with Console:: functions then I want to think about. A
> few minor changes in passing, mainly format-related.

### Revision 844

> Since WriteLn is used for logging, and it automatically appends newlines, remove
> a bunch of legacy newlines from various logging functions.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> It doesnt automatically append new lines, ive just got a big mash of text now, it might do in linux but it doesnt in windows.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Ow, yeah. This really messed up logs &gt;&lt;
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> nvm fixed it :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I hate Windows/Linux differences. :(

### Revision 845

> LilyPad:  PADfreeze() now saves state of current poll, just in case it hasn't
> been completed.  In practice, state never seems to be saved in the middle of a
> poll, but best to be safe.
> 
> Note that this &quot;breaks&quot; old LilyPad savestates, but that just means you'll need
> to wait for your pad to be initialized before loading older states for picky
> games, like you do when using states saved with other pad plugins.

### Revision 846

> Added a new CheckedStaticBox panel, which is something I like to use a lot
> (semi-working test use in frmLogging).

### Revision 847

> Included Nneeve's recent fixes to DIV / DIVU instructions, regarding MIPS
> specific behavior in div by 0and div by -1 scenarios.
> 
> Added a preliminary codebase for new IOP memory system (not anywhere near
> finished, but my laptop is failing and I don't want to risk losing it before I
> get home).
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> forgot to mark my last 2 commits as branches, sorry. :/
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> hm the Harddrive is dying? this is indeed bad.

### Revision 848

> - Nneeve fixed the Tri-Ace gamefix so Gradius5 doesn't crash with it enabled
> anymore.
> - Moved one global variable for the VU interpreters, which surprisingly speeds
> up Star Ocean 3 for me.
> - Set Flush to Zero for FPU and VU back to on. Let's see how long it lasts this
> time :p
> - Removed the FFX hack from pcsx2! It's still toggled in the GS plugins, the
> correct behaviour is having it always on.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Oh, and most likely fixed a few bugs concerning the cop2 or vu interpreters by reverting a strange hack :p
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> &quot;- Moved one global variable for the VU interpreters, which surprisingly speeds up Star Ocean 3 for me.&quot;
> Hm... how much? I don't have speedup at all.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> 85 to 87fps here.
> Given the nature of the code change, I'd mark it as random :p
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> That's like 2.3% increase, so yea don't expect to see a difference unless you do very accurate comparisions while checking the fps meter closely. :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I suppose I should probably set ZeroGS to default to the Final Fantasy Hack being on rather then off now...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Yeah, please do so :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> All right.
> 
> I'll take care of that once I figure out the best way to do so. I'm just not sure if I should turn it on by default and allow the user to turn it off, turn the current hack into a &quot;Disable FFX hack&quot; option, or just remove it...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Bets to completely remove it.
> We determined that what the hack does is correct gs behavior.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Sounds good. Guess I'll take care of that tomorrow, then. (Tomorrow probably still being Saturday, just Saturday after I've gotten some sleep).
> 
> Then it'll just be up to Gabest to remove it from GSDX, and Zeydlitz to remove it from ZZogl...

### Revision 849

> Fix the vu interpreter thing again. This should be right now (according to
> cotton, blame him if its not!) :p

### Revision 850

> General cleanup in Gif.cpp &amp;&amp; IPU.cpp. Did a bit of refactoring in Gif.cpp.
> Moved the path3hack to patches.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Always irritating when you notice typos in your comments after committing. Guess I'll get those next commit.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Great stuff, arcum. Hope you find the time and will to take care of SIF and maybe even VIF, too! ;)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Thanks. I had several projects going, and I didn't really feel like working on any of them.
> 
> So I decided to polish some code instead...
> 
> I may look at Sif and Vif at some point. I was also looking at Cache.cpp, and realizing that all the code in it is dead, broken code. Most of Decode_XA is unused, too. In fact, all that's used is one structure in the header... :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh, and if the IPU changes seem fairly minor, I managed to break the Atelier Iris 1 opening the first time on my local copy, reverted it, and redid some of the changes. :)
> 
> I'll probably be returning to it at some point.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh my. Just noticed. You know you've been coding too much when you use &amp;&amp; instead of &amp; in your sentences. ^_^
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> LOL, I also didnt notice :D
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> Freaks. :D

### Revision 851

> LilyPad:  Fixed bug detecting enabled multitap pads.  Multitap support now seems
> to be working on the LilyPad side of things now.  At least it seems to work with
> the one game I've tested, after modifying PCSX2.  Necessary PCSX2 changes have
> *not* been committed.
> 
> Still need to hook it up to the PCSX2 GUI and figure out how to say the extra
> memcard slots are all empty.

### Revision 852

> ZeroGS OpenGL/Linux: Took out the FFX hack, and turned it on by default. Removed
> a few options that weren't doing anything, and added a few into the Linux list
> that were missing.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I might do the same for the DirectX version at some point, and the Windows gui of the OpenGL port. I'm just not as familiar with either...
> 
> Would have committed some cleanup work on Sif and Vif, but:
> a) I broke old savestates. (mainly because I turned some ints to bools that clearly should have been bools.)
> b) I broke the background on FFX's opening. It looks like it was done by Gust. ^_^
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> aren't there some games wich tend to crash when the FFX Hack is forced on?

### Revision 853

> LilyPad, Plugin APIs:  Slightly changed how multitap API additions work.  Now
> enabling is handled completely by the pad plugin.  If anyone ever really feels
> like adding support for more memcards, can move it over to PCSX2 itself.
> 
> Also add some documentation to PadApi.h.

### Revision 854

> Pcsx2:  Added experimental mtap support, must be enabled through pad plugin.
> Fixed bug in default PADfreeze function that would fail to load states created
> with LilyPad when using other pad plugins.  Added support for disconnected pads
> (Mostly a convenience for mtap support, for games that use pad presence to
> assign pads to players).
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> PADfreeze bug would affect loading any state made with a pad plugin supporting PADfreeze and trying to load it with a pad plugin that didn't.  LilyPad's just the only plugin that currently support it.
> 
> Also, I updated the SaveState format, but save states should be backwards compatible.

### Revision 855

> LilyPad:  One more quick bug fix in mtap stuff.

### Revision 856

> Forgot to remove a couple debug lines.

### Revision 857

> More work on Gif.cpp &amp; IPU.cpp. Got fed up with straightening IPU.cpp up by
> hand, so I ran Artistic Style on it, and then strightened the results out.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> For anyone who doesn't know what I'm talking about, Artistic Style is a little code reformatter I use occassionally:
> http://astyle.sourceforge.net/
> 
> Since we have several programmers with several different coding styles, I don't use it that often, but it can be very useful on occassion.
> I keep it with fairly minimal settings:
> --
> indent=tab
> indent-switches
> indent-classes
> indent-cases
> pad=oper
> unpad=paren
> recursive
> brackets=break
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh, and I actually did pull a few pieces of code out into new functions in IPU.cpp, to get rid of some redundant code, incidentally...
> 

**[skynet-r...](https://code.google.com/u/117340870854796145985/)**
> 
> 3&gt;HwWrite.obj : error LNK2001: unresolved external symbol &quot;void __cdecl dmaIPU0(void)&quot; (?dmaIPU0@@YAXXZ)
> 3&gt;HwWrite.obj : error LNK2001: unresolved external symbol &quot;void __cdecl dmaIPU1(void)&quot; (?dmaIPU1@@YAXXZ)
> 3&gt;D:\EMULATION\EMULATORS\PS2\SRC\\bin\\pcsx2.exe : fatal error LNK1120: 2 unresolved externals
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Let me take a look...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> The 2 have to be declared &quot;extern&quot; in ipu.h ;)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Got it; I'll be committing shortly.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah; I didn't notice because gcc didn't care about it...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Btw, I kinda like this tool. Seems we could use it on a lot of files in pcsx2.
> (SPR, Vif, VifDma come to mind :p )
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I'd love to use it on a bunch of the files, honestly. I've already used it on a few plugins in the past. (CDVDiso and ZeroSPU2, possibly others.)
> 
> Always scan over the code afterwords, though. It'll ruin ascii art, for one. And I seem to recall some of the complex defines being messed up before I figured out the settings I wanted.
> 
> It'd be a good idea to use it on some of the really badly formatted files. (The ones you mentioned *are* some of the main ones that come to mind.)
> 
> Credit where credits due; this tool was pointed out to me in the comments on one of my revisions in pcsx2-playground...
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> uh, much edits on the IPU.
> are there noticable Changes? :x
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> No, shouldn't be. Except it looks better now ;)

### Revision 858

> Add dmaIPU0 &amp; dmaIPU1 externs. :(

### Revision 859

> LilyPad:  Fixed a binding bug due to old debug code still hanging around, added
> ability to swap pad bindings (Right-click context menu).
> 

**[DantePi...](https://code.google.com/u/118230273453543648993/)**
> 
> Сколько можно...
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> Сколько нужно.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> DantePinky все что не делается все к лучшему
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Indeed
> 

**[DantePi...](https://code.google.com/u/118230273453543648993/)**
> 
> When will make vibration?
> It is necessary to sit on sssspsx 1.6.0...
> как то так
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Huh?  Vibration has been supported and working since at least 0.8.4.
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> English only. k thx.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Vibration is working, both motors even (as opposed to ssspsx which only drives one motor).
> 

**[levanchuong87](https://code.google.com/u/levanchuong87@gmail.com/)**
> 
> Vibration? It's not work on my gamepad (made in China)
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> I don't particularly care if it doesn't work for your controller.  You either haven't configured vibration, which is hardly my fault, or your controller adheres to no open spec (In other words, it's buggy), and I can't be expected to get it working.
> 

**[levanchuong87](https://code.google.com/u/levanchuong87@gmail.com/)**
> 
> But,it's work with SSSPSX 1.6.0! I even get it vibrating without any complex Configuration.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> My code adheres to DirectInput spec.  Blame either your hardware vendor or Microsoft for your hardware or its drivers not adhering to spec.  Code is open source, so if you have any doubts about that, feel free to take a looksee.  I can't fix problems with buggy hardware that I don't possess myself.
> 

**[levanchuong87](https://code.google.com/u/levanchuong87@gmail.com/)**
> 
> I get it vibrating after going through your $%#%^&amp;@! configuration.
> WTH,why does it have to be so complicated?
> 
> And one thing: The FF Effect much too long than SSSPSX,and it's one thing which's not real.
> Ex: In GOW,when I use combo with the final strike,SSSPSX make a soft and quick vib,but your little Lily make it a whole second.
> Anyway,perhaps i don't config it properly?
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Because I believe in working with every device out there.  SSSPSX only works with devices that behaving in a certain manner.  Some devices don't like forces with more than one dimension on them, some don't like forces with a bunch of dimensions.  Some devices only trigger certain motors with periodic forces, others adhere to spec and trigger motors based on which motors you actually tell them to trigger.  My code should work with all of them, rather than just those that behave as I hope they will.  Regardless, it only takes a minute to configure, for most devices.
> 
> I vibrate until I receive a signal not to, while SSSPSX vibrates for 10 milliseconds and then stops.  If GOW doesn't tell me to stop vibrating, I don't.

### Revision 860

> miscellaneous microVU changes...

### Revision 861

> microVU: some lower opcode changes...

### Revision 862

> More cleanup. Ran Artistic Vision on a few of the files rama had suggested, and
> did a few changes that make things easier to read. Still more work to be done
> here...

### Revision 863

> removed an incompatible option from devel builds (it refuses to build),
> presumably whoever changed it wanted the debug option on, so ive removed the
> optimization.

### Revision 864

> Fixed issue with DBZ Tenchaichi 2 not booting, also fixed line endings for the
> logging to file, man that was hard to read!

### Revision 865

> Set zlib to use fast compression for savestate (big speedup for when making
> savestates).
> 
> Disabled Edit and Continue and re-enabled optimizations in devel mode (thought I
> disabled Edit and Continue earlier, but I guess it didn't get saved/committed
> correctly).
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Save states are much faster now. Thanks a lot.

### Revision 866

> Fix for crash of the titans, unbroke FF12 in my last commit, fixed a couple of
> other things. Now handles DMAs which are enabled while the DMAC is stopped, so
> they start when the DMAC is re-enabled.  Might need some testing to make sure
> stuff isnt broke :p
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Thanks
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> I guess it will break something :P
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> probably :p

### Revision 867

> Fix for Crash N Burn
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Whoa, Refraction is on a Rampage ! Go, go ! Fix everything you come across man :D
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> Next commit, everything works! :D
> 
> i wish lol
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> keep on, everything will perfect.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Yay!!!!!
> 

**[azd.bai...](https://code.google.com/u/118045889566025486146/)**
> 
> How to download these DLLs? i can't find it
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> next WTH are you talking about? XD
> nice going refraction *cheer*
> 

**[azd.bai...](https://code.google.com/u/118045889566025486146/)**
> 
> i mean how can i download this updated emulator? cause in the official website i found only the release of march the 1st
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> you can get it from the official forums

### Revision 868

> GSdx: just increasing the revision number of gsdx to test something...
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> doesn't look like &quot;just&quot; rev# raising XD
> 

**[andreabo...](https://code.google.com/u/104155387423468329075/)**
> 
> strange way of &quot;just&quot; increasing revision :)
> 

**[beenn1...](https://code.google.com/u/115994261198931596030/)**
> 
> Gabest,just let you know,this reversion crash when I hit Esc,it didn't happen in R841
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> Replaced individual pointers to the privileged registers with a large struct, so the compiler only has to care about one pointer now, but I did not notice any problem with it.

### Revision 869

> wxGui branch: More improvements to CheckedStaticBox.  It's mostly complete now,
> and I'll likely move on to implementing some new dialog boxes now.
> 

**[guhun...](https://code.google.com/u/106354323385788349758/)**
> 
> Will this new UI be used in all platforms?
> 

**[juz...](https://code.google.com/u/105659019328280989304/)**
> 
> If I remember correctly that is the very reason why they began to implement new gui in the first place.
> 
> Someone correct me if I'm wrong.

### Revision 870

> LilyPad:  Fixed a bug in list of bindings when go to config screen after running
> Pcsx2 for a bit, and some devices enabled on the config screen were not enabled
> in game (Either due to focus issues, or, more probably, due to mouse API not
> being disabled, but not running with mouse focus).
> 
> Also bug fix for cursor clipping rectangle not being reset after window resize.

### Revision 871

> I don't think we really need someone's random Thumbs.db file on the SVN.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Not really worth its own commit, but Thumbs.db files spewed everywhere just annoys me.

### Revision 872

> Increased the MTGS ringbuffer from 2 to 8mb. Fixes slowness in games with lots
> of data moving.
> (Xenosaga series for example)
> 

**[crushtes...](https://code.google.com/u/113612106675295778459/)**
> 
> Thanx rama, this sounds very promising. I have a feeling (wishfull thinking?)it will affect many other games with slowness probs.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Depending on how much difference this makes, might be interesting to have this adjustable in one of the dialogs...
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> great ^^ but now i'm curious why don't we set all buffers a notch higher? is it because memory bandwith?
> 

**[vesnikos](https://code.google.com/u/vesnikos@gmail.com/)**
> 
> whats the impact on overall performance by doing that?
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Mostly it just benefits games which make frequent use of large texture uploads, since those large uploads were previously 33-50% th size of the mtgs buffer and caused the MTGS to stall to the point of nearly being single-threaded in nature.
> 
> The buffer was supposed to be 4MB but it was bugged and set to 2MB instead.  8MB yields a very small benefit over 4MB on a select few games such as XS.
> 

**[veaac.fd...](https://code.google.com/u/117997593689504906393/)**
> 
> Does this improve the slow mech scenes in XS2?
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Nope, the mech scene slowness is a GSdx problem.
> 

**[Xeli...](https://code.google.com/u/111226943598339957997/)**
> 
> I'm going to test this when I get home tonight.  Quick question though (since I'm an impatient ass  :D ).  Is Breath of Fire V one such game that'll be affected by this?
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> BoF 5 is slow because of one function in GSdx thats not optimized.
> Doing a profile guided build of gsdx using this game fixes it.
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> Which?
> 

**[CadeFost...](https://code.google.com/u/100991677312579129520/)**
> 
> Nice work!Does it Fix Tales of Legendia Slowness or is it gsdx bug too?
> 

**[kraka...](https://code.google.com/u/117791922811410217938/)**
> 
> Gabest, I've sent you on the forums the modded function by chickenliver, if you want to take a look at it. I think it would be worth it.
> 

**[rodiablo...](https://code.google.com/u/100226718327213712404/)**
> 
> OMG. Thanks very much, Jake! I tested Xenosaga with my usual setup and noted an amazing increase in performance with my poor E2180 @ 2.8GHz. Xenosaga is one of my few and favorite ps2 games. Again, thanks very much :)
> 

**[rodiablo...](https://code.google.com/u/100226718327213712404/)**
> 
> Sorry, I said Jake :P I meant ramapcsx2. I was reading the changelogs and got confused when writing this. Anyway, sorry rama for the mistake. And Thanks very much again and again =)

### Revision 873

> GSdx: updated the delay loaded directx dlls to match the latest sdk
> 

**[andreabo...](https://code.google.com/u/104155387423468329075/)**
> 
> any real difference using older directx versions? because i have a modde dx10 on XP but it is stuck at rev &quot;39&quot;.
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> It will search for the dll version it was compiled with, but I don't think dx10 would work on xp anyway.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> There are modded 'hacks' of DX10 available that do work on XP, so long as you have a DX10 compliant video card.  They get updated later tho, since obviously they're not a microsoft thing.

### Revision 874

> A few tweaks to more often called functions = general speedup :)
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> How much more fps?
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Ghe, test it, will ya? :p
> Its not much, but its there..
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> When rama talks about speedups he means like 85 -&gt; 87 FPS. j/k :p
> 

**[nickolas...](https://code.google.com/u/110652237004193081318/)**
> 
> Even 1 fps is significant. Little by little folks and even an atom cpu will be able to play at normal speeds all the games. J/K
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Ami.Mizuno.87:
> Exactly, and that in every game. For free.
> Add that to the 20 other small speedups and see where you are then ;)
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Nope the speedup really is here, i get about 5-12 fps+ in MGS3 and about 3-6+ in God of War, didn't tested my other games yet, anyway thanks Rama

### Revision 875

> wxGui Branch: Added some console logging code (not yet finished).  Can't really
> use wxWidgets built in version because it's not extensible (grr).

### Revision 876

> wxGui branch: Merged with trunk (2 weeks of changes!)

### Revision 877

> Shortcut for intc_stat reads. Speeds up games that use it a lot.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> 85-87? :P
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Thanks for all those tweaks Rama. I come along observing Pcsx2 for a long time, I know that those little improvements makes a great difference in the end. An 1 Fps gain tweak is worth gold xD

### Revision 878

> &lt;cotton&gt;for april fools i can put on my next commit that microVU is finished and
> doubles fps
> &lt;cotton&gt;but i guess i shouldn't do that on the svn :D
> &lt;cotton&gt;or maybe i can &gt;.&gt; &lt;.&lt; &gt;.&gt;
> 

**[crushtes...](https://code.google.com/u/113612106675295778459/)**
> 
> :) imagine that!
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Hehehe !
> 

**[fnh800](https://code.google.com/u/fnh800@gmail.com/)**
> 
> lol
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> oh, it fix the green screen issue for GoW2. :D
> 

**[valeri...](https://code.google.com/u/102305317514802118637/)**
> 
> junrgao:
> is the green screen problem is solved, but GoW2 PAL version at the end of the mission (the cavern hand) the game freezes on the movies and does not go ahead .... sorry my English

### Revision 879

> Still messing with Sif, Vif, and SPR.
> 

**[saku...](https://code.google.com/u/103038722609933226153/)**
> 
> VS2008 compile error - Sifcmd.h(61) : error C4430
> 

**[skynet-r...](https://code.google.com/u/117340870854796145985/)**
> 
> 1&gt;d:\emulation\emulators\ps2\src\pcsx2\Sifcmd.h(61) : error C4430: missing type specifier - int assumed. Note: C++ does not support default-int
> 1&gt;Sif.cpp
> 1&gt;d:\emulation\emulators\ps2\src\pcsx2\Sifcmd.h(61) : error C4430: missing type specifier - int assumed. Note: C++ does not support default-int
> 

**[saku...](https://code.google.com/u/103038722609933226153/)**
> 
> /trunk/pcsx2/Sifcmd.h
> line 61 : u32value; -&gt; u32 value;
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Already noticed. I'm just in awe that that compiled and ran in Linux. And even emulated several games properly.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> It'll be fixed in a moment.

### Revision 880

> How that compiled with a space missing, I may never know...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I really have to assume value isn't used for much. :)
> 

**[silicon...](https://code.google.com/u/106377873407375563112/)**
> 
> I think declaring stuff like that in C/C++ defaults to int, if I remeber
> correctly.
> 
> *nuts*
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Right, but anything trying to access &quot;value&quot; should have errored out. Unless it's unused, anyways...

### Revision 881

> wxGui branch: major progress on many fronts!
> 
> * Added new files AppConfig.cpp and StringUtils.cpp, and removed memzero.h
> (we'll use the win/linux platform dependent implementations)
> * Enabled wxWidgets memory tracing since we don't use a memory trace util of
> our own.
> 
> * Switched many instances of std::string to wxString.
> * Added preliminary support for configuration settings and ini file creation.
> * Added a set of parsing and splitting tools to StringUtils.
> 
> * Set it up so that the Console log is attachable to the main window, when
> dragging (fun!)
> * Main window and console log window record and restore window positions
> between runs (only partially implemented yet)

### Revision 882

> wxGui branch: Moved and renamed some files and classes.  I'm quite a bit more
> fond of the C# / Java naming schemes for forms and dialogs over the wxGlade
> frm/dlg prefixes.  Namespaced all dialogs into Dialogs::.  (all two of them at
> this point, but many more will come! .. someday)
> 

**[kenzozus...](https://code.google.com/u/106080313852194205840/)**
> 
> ..\WinMain.cpp(84) : error C2143: syntax error : missing ';' before '*'
> ..\WinMain.cpp(84) : error C4430: missing type specifier - int assumed. Note: C++ does not support default-int
> ..\WinMain.cpp(85) : error C4430: missing type specifier - int assumed. Note: C++ does not support default-int
> ..\WinMain.cpp(86) : error C2065: 'argv' : undeclared identifier
> ..\WinMain.cpp(87) : error C2146: syntax error : missing ';' before identifier '_argv'
> ..\WinMain.cpp(87) : error C2065: '_argv' : undeclared identifier
> ..\WinMain.cpp(100) : error C2065: 'argv' : undeclared identifier
> ..\WinMain.cpp(100) : error C2059: syntax error : ')'
> ..\WinMain.cpp(103) : error C2065: '_argv' : undeclared identifier
> ..\WinMain.cpp(103) : error C2065: 'argv' : undeclared identifier
> ..\WinMain.cpp(103) : error C2064: term does not evaluate to a function taking 1 arguments
> ..\WinMain.cpp(106) : error C2065: 'argv' : undeclared identifier
> ..\WinMain.cpp(106) : error C2065: '_argv' : undeclared identifier
> ..\WinMain.cpp(118) : error C2065: '_argv' : undeclared identifier
> ..\WinMain.cpp(127) : error C2065: 'argv' : undeclared identifier
> ..\WinMain.cpp(127) : error C2065: '_argv' : undeclared identifier
> ..\WinMain.cpp(137) : error C2065: '_argv' : undeclared identifier
> ..\WinMain.cpp(146) : error C2065: 'argv' : undeclared identifier
> ..\WinMain.cpp(146) : error C2065: '_argv' : undeclared identifier
> ..\WinMain.cpp(149) : error C2065: '_argv' : undeclared identifier
> ..\WinMain.cpp(157) : error C2065: '_argv' : undeclared identifier
> ..\WinMain.cpp(158) : error C2065: 'argv' : undeclared identifier
> ..\WinMain.cpp(161) : error C2065: 'argv' : undeclared identifier
> 
> Error log. :(
> 

**[spam.Sai...](https://code.google.com/u/107111029825720561696/)**
> 
> compile the debug version not the release config
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yeah I hadn't even bothered to test compilation of release builds on that branch yet.  Noit much point after all -- it doesn't actually run anything yet. :)

### Revision 883

> Implemented some more vtlb optimizations: Regalloc should be working a bit
> better now, and removed some unneeded code on the LWL/SDL/etc interpreter
> callbacks.
> 
> Emitter: Added Rm/RmOffset forms for AND32 - Untested.  I'm pretty sure they're
> valid instructions but I could be wrong.

### Revision 884

> More vtlb optimizations: Switched over to full const resolution of the TLB, and
> added a shortcut for the INTC_STAT register (replacing the one rama added to
> HwRead.cpp a couple days ago).

### Revision 885

> Final pass of today's vtlb optimizations: Improved the codegen for const-
> propagated direct reads and writes (very minor optimization).
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> Optimisations are almost always good...
> 
> Can someone tell me is making PGO build for my most played game worth doing?.. It seems that there's almost no perfomance boost... Maybe I'm doing something wrong, I have no experience with that... Tried to make PGO build for pcsx2 and gsdx for Final Fantasy X...
> 

**[kraka...](https://code.google.com/u/117791922811410217938/)**
> 
> The general speed increase is 1-2%. Sometimes it's more, sometimes it's less.
> 
> A very few games benefit more, especially in case of gsdx (but then again, gsdx has other problems when doing PGO...)
> 
> AT any rate, all our betas of the pcsx2 exe already have PGO, you could just use those...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Yeah, don't expect pgo to speed up your casual games (especially ffx).
> It helps on many other areas of emulation, but not so much with games fps.
> 

**[Xeli...](https://code.google.com/u/111226943598339957997/)**
> 
> Optimizations are always a good thing no matter how small they are.  Today's slew of updates makes me very happy.
> 
> With rama's advice, I did a PGO build of Gsdx and PCSX2 on BOF V.  After an agonizing profile session, the speedup was well worth it.
> 

**[saku...](https://code.google.com/u/103038722609933226153/)**
> 
> Good job.
> Don't work too hard.
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> I found only one noticeable improvement in FFX after building PGO build: When you're on a savestate selection screen, moving between save states and some other menu items is much more responsive...
> 
> To krakatos: What do you mean saying &quot;all our betas of the pcsx2 exe already have PGO&quot;?.. I thought PGO is game specific somehow...
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> whats PGO?
> playground?
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> PGO Profile Guided Optimization
> http://forums.pcsx2.net/thread-5461.html
> 

**[kraka...](https://code.google.com/u/117791922811410217938/)**
> 
> eliofur, that's not exactly correct. Not for a program as complex as pcsx2. Well, you can do that but it's not really worth it. What IS worth is doing PGO on a good pool of &quot;cases&quot;
> 
> Read here for a more detailed explanation
> http://forums.pcsx2.net/thread-5503-post-36430.html#pid36430

### Revision 886

> T/D flag interrupting was missing on the VUs.
> Nneeve implemented it :)

### Revision 887

> GSdx: the BoF5 speed fix
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Thanks a lot :)
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> *eagerly awaits GT4 fix*
> 

**[DantePi...](https://code.google.com/u/118230273453543648993/)**
> 
> Gabest,it's a fix for god of war 2
> Now there is no green background, there was a sphere of visibility and the condensed fog
> Can to you it will be possible to continue idea
> Author - ZEROx
> http://www.emu-land.net/forum/index.php?action=pm;sa=send;u=14400
> 
> http://www.emu-land.net/forum/index.php?action=dlattach;topic=3834.0;attach=15719
> 
> Как смог так и перевел,не обессудьте)
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> cannot download it, I'm not registered there
> 

**[CadeFost...](https://code.google.com/u/100991677312579129520/)**
> 
> thank you gabest.works fine!
> do you happen to know what causes the Tales of Legendia slowness (i think it's gsdx hardware mode based as software mode works much quicker (but not playable)))Thank you (sorry that i ask you this question via comments)
> 

**[DantePi...](https://code.google.com/u/118230273453543648993/)**
> 
> Sorry
> mirrorh-http://www.rapidshare.ru/993802
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> X-pad doesn't want to builds:
> Error	7	error C3861: 'XInputEnable': identifier not found	d:\Dev\Emu\PCSX2\plugins\xpad\xpad.cpp	666
> Error	8	error C3861: 'XInputEnable': identifier not found	d:\Dev\Emu\PCSX2\plugins\xpad\xpad.cpp	694
> 

**[Xander.S...](https://code.google.com/u/103524309506201141267/)**
> 
> --------------
> To zantezuken:
> --------------
> Apparently VS2008 installs part of the windows platform sdk v6.0A. The bad thing about this is that it includes a XInput version from september 2007, which doesn't include some features. And even if you add the DX SDK lib and include directories, VS2008 still prefers the files in the windows SDK for some reason.
> 
> SO, long story short; you need to install the latest windows platform SDK. Here it is, in .exe or web install form: http://www.microsoft.com/downloads/details.aspx?displaylang=en&amp;FamilyID=e6e1c3df-a74f-4207-8586-711ebe331cdc

### Revision 888

> Oh well, a problem with the T/D flag code made the bios screw up.
> Since it can't be fixed without further code in superVU, full revert for now :/

### Revision 889

> Fixed a bug from an earlier vtlb commit that caused some slowdown when INTC_HACK
> was disabled.  Turns out games spinning on INTC_STAT don't do it in a way that
> allows the recompiler to propagate consts.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Btw, 32 bit resolution is also unneeded option -- it appeat in sources, but really does not do anything.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Oops. Sorry, miss a revision to comment :-(.

### Revision 890

> wxGui branch: Fixed Release build errors, removed WinMain.cpp and Remote
> Debugger stuff from the build project (slowly but surely eliminating
> dependencies on old code!!), and added AboutBoxDialog files, which I plan to
> work on next.  (gotta have an about box!)

### Revision 891

> Fiddle with ProcessFKeys a bit, and hack in a key to turn logging on and
> off(F10).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Dev note: The extra modifier keys I put in that new struct should work, but haven't been tested much.
> 
> Also, some function keys are used with modifiers by the system. alt or control with F9-F12 have conflicts in Linux, at least under XFCE, for example.
> 

**[saku...](https://code.google.com/u/103038722609933226153/)**
> 
> Release Build Compile Error.
> ..\..\SourceLog.cpp : error C2065: 'enableLogging'
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, only checked the dev build, mainly because I was testing both Windows and Linux, and it slipped through the cracks. Easily fixed.

### Revision 892

> Patch r891 so the release build builds.

### Revision 893

> Multitap should now work in BIOS (Oops).

### Revision 894

> wxGui branch: Finished the About Box!
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> oops, this is a partial commit which does NOT compile.
> I'll have a compiling commit soon.

### Revision 895

> VU:
> fixed 1-cycle branch delays
> fixed an issue with FDIV instructions whose operands are vf00
> EE:
> fixed recompilation of SRA and SRL when shift amount is 0
> fixed conditional recompilation #defines a bit
> 
> (as an aside, this fixes a crash in Ratchet and Clank, but the game has other
> issues)
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> I glad that now you're officially in the team :P
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> I doubt PCSX2's ever had this many active coders, even after all these years it's still going stronger than ever. That's really nice to see.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Sweeet! One more talented developer.
> 

**[alfre...](https://code.google.com/u/110691038924677600683/)**
> 
> Welcome Nneeve!
> 

**[Romanyun...](https://code.google.com/u/100304478994871298977/)**
> 
> Welcome!
> 
> Thanks for your good work.
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> Finally, you are here!

### Revision 896

> Fixed devel building again, assumably as jake turned the optimizations back on
> that he didnt want them off.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Devel builds *should* work fine with debug information format 1 (which is a program database without edit and continue).  I did a clean rebuild of devel and ran into no errors.  What errors are you getting?
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> it was saying /Ox and /ZI are incompatible and refused to build with them on, so i turned /ZI off completely, then moaned it needed /Zi or /ZI for minimal rebuild, but the updated one puts /Zi on, its happy with that :p

### Revision 897

> went a bit mental lol :P
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yeah I assume a full rebuild fixed the problem on your end. :)
> 
> Whenever core target settings change it's a good idea to full rebuild (debug formats, rebuild types, linking types, etc).  Usually not needed for basic project changes tho, like adding/removing files (although sometimes with incremental link enabled, removal of files from a project also requires a clean rebuild).
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> well VC was whining about the options :P initially it wouldnt build, so i removed the option it was complaining about, but it wanted it for minimal rebuild, just at a lower setting lol

### Revision 898

> Further fix for crash n burn (videos were invisible) hopefully fixes ATV too,
> but i dont have it to test.

### Revision 899

> wxGui branch: Added the About box, and embedded images/icons into the exe.
> Since images are embedded now, I moved them from the /bin folder to the
> /pcsx2/resources folder.

### Revision 900

> Reworked the unpacking code in Vif.cpp.
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> I get a few warnings here:
> 
> 1&gt;..\..\Vif.cpp(435) : warning C4390: ';' : empty controlled statement found; is this the intent?
> 1&gt;..\..\Vif.cpp(436) : warning C4390: ';' : empty controlled statement found; is this the intent?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I see it. That's the trouble with lots of copying and pasting. Fixed in r902.
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> Happy 900th commit in either case :)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> That was definately needed, however the code is rarely used due to the SSE version being forced on.  Can sometimes be good for debugging tho :P
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> This commit breaks Ape Escape 3.
> SuperVUGetProgram is called with a startpc of 0xffff9e60
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> You tried revision 902, right? I missed two size--; in this revision that I put in there.
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> Yes, forgot to mention, game is still broken in r911.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Well, noticed one issue so far.
> 
> Several of the unpack functions move the data into a function of a different type before passing it to UNPACK_PART_, which assumes it's a u32.
> 
> I just changed that function to a template. Still getting the same issue, but I may be closer...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> OTOH, it's passing to a function that looks for a u32 anyways, so that may not be the issue...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Looks like it's due to the change in where size is decreased. Makes very little sense to me, since as far as I can tell, the only operation being done after it is _vifRegs-&gt;offset++; , but who knows with these things.
> 
> I'd made enough changes by the point I spotted that one that it immediately went to the start screen, with no one running towards the screen, so I have to figure out what behavior I changed while doing that...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Fixed the friggin' thing by changing two pieces of preexisting code that looked wrong (That I hadn't modified in this revision). I have no idea why this worked previous to this revision.
> 
> I'm going to do a few tests before committing, and clean up the changes I've made.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> See r912.
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> Interesting: r900 to r911 (inclusive) had the loading screen of outlaw tennis fixed, before r900 and in r912 and up - the screen has one of the loading box's corners in a different place.

### Revision 901

> wxGui branch: Removed some win32 platform-specific code in main.cpp.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> The default paths thing is confusing.  I know it's doing what I want it to for Win32, but it's unclear to me what the expected behavior for linux should be, and if it would be achieved with something #ifdef-free.  Maybe GetDocumentsDir()/GetAppName() is ok on linux also?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Well, GetDocumentsDir looks like it returns the home directory, so that would probably work. I was going to suggest using GetAppDocumentsDir instead, but the fact that it returns GetDocumentsDir if the app directory doesn't exist could cause issues...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> GetAppDocumentsDir returns a location on Win32 which is hidden and mostly unreachable without jumping through a lot of hoops, so it doesn't &quot;fly&quot; too well for things like savestates, screenshots, or memcards (but could be passable for ini files, except at the point we have everything else saved in the User Documents, might as well save the inis there also).  So GetDocumentsDir is a must on Win32.
> 
> Ideally I'd like to have it optionable to use either the user documents folder (GetDocumentsDir), or act as currently and use the pcsx2 working directory -- since that's potentially convenient for testing purposes.  Although really the only thing that needs to vary from sandbox to sandbox is the ini file portion (which in turn can direct pcsx2 to different memcards, plugins dirs, etc).  So the question then is when to decide to load/save ini's to the pcsx2 working dir, or load/save them from the user documents dir.  (perhaps that could be a function of Release vs. Devel/Debug builds?  Dunno)
> 
> Also, for the record, wxWidgets places the &quot;global&quot; ini file in c:\windows\, which is total fail as far as I'm concerned.  I'm not interested in having local and global ini settings anyway.  Local only is all we need.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I'd like to have that option, too, especially since I've had requests for it on the Linux side.
> 
> I think it'd be better to have it be switchable in the program. The only trouble is figuring out how to have the program remember which setting to use. (Can't put it in the ini file, after all.)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Hmm, that might be doable actually.
> 
> The trouble with Win32 side is that the /program files folder is write-protected on Vista nowdays, so Pcsx2 needs admin access to run, and then it runs through some virtualized filesystem that grants write access to that one program only.  So in order to save .ini files into /program files Pcsx2 has to be run as admin.
> 
> However, if Pcsx2 is run from outside /program files, then presumably it works, and an advanced user could then enable the alternative ini file option (which would save the ini to the program;'s working folder).
> 
> As for loading, Pcsx2 would attempt to open the .ini file in it's working folder first, and if missing or empty, fall back on the one in the Documents folder.  That way, when you enable the 'working dir ini' option, it creates the ini in the working dir, and will then opt to use it from then on. :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> To clarify my incoherence: the virtualized filesystem in Vista is slow, which is why it's nice to avoid it, even if granting admin access to Pcsx2 is otherwise fairly easy.  That's the primary motive for the new wxWidgets branch using /My Documents as the home folder.
> 
> (and granted it *does* make more sense from a sysadmin standpoint, since program installations and data files are always safer having a degree of separation -- makes running backups and reinstalling apps easier and safer, etc).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That and it also means that different users can have different preferences, which is a bonus.
> 
> I like doing it as a fallback, though. And the preference takes care of the remaining issue of people not knowing where their preferences went to an extent.
> 
> Other things on the new gui:
> a) Should the frame limit settings actually be in the Cpu dialog, should we reshuffle things?
> 
> b) What do you think about managing the savestates through a dialog box instead of the current menus? Seems to me that we could get a bit more flexability that way...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> On a), that should be &quot;*or* should we reshuffle things?&quot;. Like having one central preferences dialog, moving it to adavanced, giving it it's own dialog box, etc...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> On a) I've already alloted a menu option under &quot;Video&quot; for it.  The Video menu will have a section of Pcsx2-side options (MTGS / Frameskip) and then whatever the GS plugin programs into it through the future plugin API for adding menu items to the gui. :)
> 
> On b) I'm kind of impartial since I don't really use the menu option much.  Although a dialog does sound nicer, since it could, for example, sort the savestates by timestamp for the user (which would be useful indeed).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Well, as plugin api changes, remember, the future is now. Feel free to make whatever changes you want to the new api files in common (common/include/Pcsx2*.h, PluginCallbacks.h, and the api folder). ChickenLiver's already made a bunch of changes to the plugin api.
> 
> Reminds me; if we're going to do anything with Pcsx2 sending iso file names to the cdrom plugin to load, we should put the hooks in now...
> 
> As far as the dialog goes, I was thinking ability to delete saveslots, copy them to other slots, import them from external files, export them, and assign labels to the save slots.
> 
> Timestamps is a good idea. And if we were feeling really ambitious, send a snapshot message to the GS plugin if saved from the keyboard, and give thumbnail images of the screen.

### Revision 902

> Fix typo in r900.

### Revision 903

> pcsx2:
> - removed some obsolete 'iCWstate' code.
> 
> microVU:
> - implemented more rec first pass stuff for the lower instructions.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> this change log is so simple.....
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Cottonvibes commit legacy grows!  He has uncovered the profoundness of simplicity in his latest commit log!
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> If you ask me, the last two comments were way too simple.  If you're going to make completely pointless comments, at least use complex sentences!

### Revision 904

> Assorted cleanup. A few compilation errors went away, a few useless variables
> are gone, a few if statements are now case statements. Added comments on a few
> potential problem areas.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Well this is going to be a fun one to merge with the wxGui branch. ;)
> (the swath-like changes to misc.cpp will conflict heavily with the wxString modifications I had to make on the wxGui side -- so likely some of the formatting changes will be lost when I do the merge)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> With Main.cpp, it's mainly that I copied back in ProcessFKeys from r891, and changed it just enough to have the changes in r891 work, losing the formatting changes I had made (as well as a bug that had crept in somewhere).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Misc.cpp, I mean.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I'm doing my merge now, and I just realized that Misc.cpp is completely butchered. :/  All the tabs were removed and replaced with spaces, and it was expanded to 8-character tabs.  So nothing lines up at all anymore. :(
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Also, look at vssprintf.cpp -- A single line change where it added a space to the while loop semicolon (yay?), and then removed the tab and replaced it with spaces.  (sigh)
> 
> I assume this is that util you mentioned doing these oddball things.  In any case I think I'm going to revert Misc.cpp.  It's totally fuxored in its current state. :(
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Actually, didn't use that utility at all this commit.
> 
> The space was just me getting rid of a silly compiler warning. No idea how the tab turned into spaces, though. I normally do the reverse.
> 
> With Misc.cpp, the problem is probably that I copied it straight from browsing r891 on the google code website.

### Revision 905

> wxGui branch: Did some heavy work on the configuration/ini stuff.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Just to check, is wxgui compilable on Windows right now?
> 
> Or does it give you lots and lots of errors about wxStrings?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Just curious whether it's just Linux that's broken at the moment...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> It works fine here.  I removed several files from the Win32 build, though.  WinMain.cpp, for example (I moved the Languages part at the bottom to another file temporarily since I still had dependencies on that code).  I'll be removing a lot more shortly.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> All right.
> 
> Just wondering, because on my side, the exception code is refusing to compile unless I wrap every string even remotely related to it in wxT, change c_str()'s to mb_str()'s, and format_string to wxString::Format.
> 
> And at that, I still haven't gotten it to compile.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> ugh.  That doesn't sound too promising.
> 
> There are platform inconsistencies in how wxString converts to and from std::string, and we're going to have to resolve the precise behavior in order to come up with a neat solution that satisfies both Windows and Linux/GCC.  Clearly on Windows, the conversions are working pretty well (at least to now -- I'm still not to the point where I can enable unicode here).  Maybe once I get to that point, the code will compile more consistently.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> You know, it occurs to me; I'm using the unicode version. I bet that that's why it's still compiling properly on your side...

### Revision 906

> Fixed a simple bug from one of arcum42's cleanups.
> 
> Cleaned up multitap code a little in both PCSX2 and LilyPad.
> 
> Some extra safety checks in LilyPad when loading state.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> BaseblockEx.h was checking if id was -1 and then using it directly as an index in a vector.  Returned -1 regardless of how things turned out, but still...just not a good idea.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Just to be clear, not meant as a criticism of arcum or his cleanups.  Looks like the code could really use it.  (And that should be idx, not id).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, if I'd noticed that the -1 matched the index, I'd have done the parenthesis differently. I wasn't absolutely sure at the time; that's why I left the comment there.
> 
> Everything was running properly in the games I checked, but I'm always amazed how much you can break in pcsx2 and still run things.
> 
> And no offense taken. Part of why I committed when I did was that I felt that if I kept going with the cleanup, I was sure to break something, and I didn't want to start from scratch when it did. (Which has happened in the past)
> 
> And, yeah, cleaning up the code's been an ongoing mission for quite some time of mine, though the Linux port takes priority. I remember doing several cleaning passes back in playground, too, mainly based on compiler warnings...

### Revision 907

> wxGui branch: Removed several unneeded files from the Win32 builds (removing
> them since I can reference them from trunk, and if they're deleted I won't have
> to spend time merging possible changes and stuff later).

### Revision 908

> wxGui branch: Merged with trunk up to r903, and resolved some Win32
> compilation/link errors.

### Revision 909

> wxGui branch: Finished merge, and added a new wxConfig28 project file that
> allows the wxCore and wxBase libraries to compile in parallel on multi-core
> CPUs.
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> There always been some annoying glitch on the main window... Some kind of border around logo (image) containing last state of the screen... It doesn't refresh correctly... I didn't tried it on Vista, but on XP it was always there...

### Revision 910

> Found a small typo in IPU, don't know what videos it will effect, but it could
> have potentially stopped them working :P
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> It was first appeared in r601. No, I seen no troubles around r601.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Using 64 bit accesses for the command bits of most hardware registers is technically invalid (I think there's a couple GS exceptions, and the 128-bit FIFO of course).  So chances are the 64 bit IPU writes are never used, or used once by something but in a non-important manner the the PS2 itself might in fact ignore.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> That is, that would be an explanation why it didn't appear to break anything. :)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> probably the case, but id rather not have the bug there just in case xD

### Revision 911

> Revered Misc.cpp and vssprintf.cpp from r904.  See r904 comments for details.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Also, I removed some options from the .vcproj, but these should have *no effect* -- they were just duplicating defaults assigned by the IncrementalLinking property sheet.  I'm trying to keep the projects as dependent on property sheets as possible, since it ensures pcsx2 and most plugins have consistent settings across build targets.

### Revision 912

> Fix the breakage on Ape Escape 3 from r900. Clean up the unpacking code some
> more while I'm at it.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> In UNPACK_V2_32, it was passing 0 instead of data for W. I have no idea why, and removing that, and a const that probably shouldn't have been a const did it.
> 
> Hopefully this didn't break anything else, but if it did, I'll hunt around in this code again.
> 
> I probebly will mess with this code again. After all, if I templated UNPACK_V1 - UNPACK_V5, all those other functions are mostly extraneous...
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> Sent you code explaining why it did that.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Thanks.
> 
> Wonder how accurate it is right now. I was tempted just to revert it back, but I really didn't like leaving those defines there...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> For the record, neither not writing a 0(the code in this revision) nor writing a 0 in that function(the code before I reworked it) were correct. It only writes a 0 there at certain times (at the end of a 64 bit block). That's what r916 was about...

### Revision 913

> Implemented another block lookup method.
> Fixed an unused instruction in the emitter.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yay my awesome emitter contribution!  Woe is my copy/paste jobbing!

### Revision 914

> LilyPad:  Fixed &quot;Swap with Pad 1&quot;
> 

**[DantePi...](https://code.google.com/u/118230273453543648993/)**
> 
> Vibrations are not present now
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Nothing in this change should affect force feedback.  When I added multitap support, did make a change that would destroy old force feedback vibrations, but that was well over a week ago...
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> Vibration bindings, that is.

### Revision 915

> microVU: more recompiler first-pass implementation stuff...
> 

**[Xeli...](https://code.google.com/u/111226943598339957997/)**
> 
> Kudos for making consistent updates to this.  When do you suppose this will finally go live?
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> it won't &quot;go live&quot; till krakatos and the rest of the beta testers thoroughly test it and its more compatible than the current vu recs.
> 
> but if you're asking when its going to be 'usable', probably in 1~2 months.
> it would be sooner if i didn't have school+work+boredom dragging me down :(
> 
> also every time i think i'm almost done with it, i realize there's some complex problems that have to be solved/implemented.
> its pretty annoying TBH, i'm past the 'fun' part of coding this thing, and its more the 'annoying and hard' part right now...
> 
> anyways, i don't want all my work to be in-vain, so that's my motivation for finishing this thing xD
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> I look forward to testing the finished code :)
> 

**[xat...](https://code.google.com/u/100479285559259186124/)**
> 
> If you don't mind my asking, what is the idea behind microVU?
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> &quot;more compatible than the current vu recs&quot;
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> I like the explain rather than the change log :P
> 

**[andreabo...](https://code.google.com/u/104155387423468329075/)**
> 
> more compatible and multi thread aware i think
> 

**[lutfime2...](https://code.google.com/u/102970364622524234282/)**
> 
> see this...
> http://cottonvibes.blogspot.com/2009/03/what-is-microvu.html#comments
> 

**[keb...](https://code.google.com/u/106592800872816937644/)**
> 
> nice reading, at least now i understand more of the crazy talk in the changelogs

### Revision 916

> Did some testing on the V3_# unpacks, they do some strange stuff for what goes
> in the W vector every 6qw of original data.  Also fixed the use of the size
> variable so Xmen works again.
> 
> Note: Nobody will notice this as SSE unpacks are forced on (for now)
> 

**[wisestud...](https://code.google.com/u/103597336786772701411/)**
> 
> GRADIUS 5 and some other game is broken since rev 912。Anyone can fix it?
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> i haven't looked at the code in detail, but in this function:
> static void _UNPACKpart(u32 offnum,  u32 &amp;x, T y, int size)
> 
> you removed the ampersand in &quot;int &amp;size&quot;
> 
> but later on it does:
> size--;
> 
> so either the 'int &amp;size' was correct before, or the 'size--;' should be omitted (since the variable isn't used again)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Well, I know before what it was doing was checking if size was less then 0 each time, and decreasing it, so that if it ran out of data to unpack, it wouldn't keep unpacking. (though I'm not sure that's actually needed.).
> 
> Though that probably should have been &lt;= 0, thinking about it. But that's why it was a reference before. I was basically carrying over what it was doing with size before the rewrite, trying to keep the code as close as possible to the way the defines used to be set up.
> 
> So unless that isn't needed, it should be a reference. For that matter, we probably need to set up the SSE Unpacking functions to handle W properly on V3 now, too...
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> the problem was, because it was a pointer to the size variable (rather than passing it), once size was zero i was doing the check and Ape Escape would crash again, some games only have say half the packet left over so it might do 1 or 2 vectors, so it would do that once or twice, size would become 0, then try and do it again and crash because &quot;size&quot; doesnt exist (VS quirk? maybe) but this also effected XMen as it has 2 vectors to write at the end of each packet, so without the size check it would write 2 vectors of crap then start in the wrong place with the new packet.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> wisestudiodev: Ill have a look at that tonight, i think i have a Gradius V dump, if not ill hunt one down ;p
> 

**[wisestud...](https://code.google.com/u/103597336786772701411/)**
> 
> Thx refraction;)

### Revision 917

> Emitter renovations of a large scale sort (only up to phase 1).  Intel's 'group
> 1' instructions now use a completely new ModRM/SIB encoder, along with a nicely
> object-oriented interface.  I created some macros to retain backward compat for
> now, and will continue implementing the rest of the instructions later as I have
> time.
> 
> Also: Removed x86/64 instructions from the emitter.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Sorry, where WriteRmOffset defined? It used in ix86.cpp:442, and I see you remove this function from header.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> And gcc disallow to wrote (ix86.cpp:45):
> 
> const x86IndexerType ptr;
> 
> without initialization. I comment this line, and it's compile and run.But maybe you want to made initialization?
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> WriteRmOffset used in ix86.inl, not in cpp.
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> hm, but why not just use xbyak? :P

### Revision 918

> Linux compiles again. Added back in potentially obsolete code, since it's still
> called.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Where were you getting the const error?
> The const should be added to a function (or more), and not removed from the variable, preferrably.
> 
> This is a problem with how MSVC and GCC differ in template code handling.  Msvc doesn't parse templated code unless it's referenced.  GCC does.  So GCC picks up errors that don't exist on msvc for unfinished code (annoying).
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> ok, I checked and I can find no reason that value shouldn't be const.  Can you poaste her the errors you get when it's const, so I can figure out why GCC's being annoying again?
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> This value could be const -- it could not be uninitialized.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Right; the error is because you didn't set it to equal anything in ix86.cpp. A const, by definition, can only be initialized once, when you create it, and if it's not initialized, it's value is undefined for the rest of the program. And gcc is not willing to let you get away with this.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> It's *supposed* to run the default contructor.  I'll just add an explicit constructor, even though it's not supposed to be necessary.  Whatever. &gt;_&lt;
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I've uploaded a patch into  Issue 139  for trial.  Check the description for details.

### Revision 919

> Switched the emitter over to using Thread-Local storage (TLS), which removes all
> the templates and brings us back to a more traditional-looking, macro-free, and
> intellisense-friendly implementation.  Plus it's a lot less prone to errors and
> will make debugging easier down the road.  (next commit will rename the files
> back to .cpp and get them out of the header includes)

### Revision 920

> couple of changes, very minor speedup

### Revision 921

> Reverted the emitter back to a c/cpp form from inl files (probably wasn't
> necessary, but I don't like having code in header/inl files when I can help it).
> Also:
> 
> * Fixed a couple potential bugs in some Rm forms of MMX instructions.
> * Improved compilation times by isolating BaseBlockEx.h to the files the needed
> it (it uses STL junks).
> * Removed some dead code form emitters and BaseBlockEx.

### Revision 922

> Implemented the 16 bit forms of Group 1 instructions into the new emitter.

### Revision 923

> More updates to the new emitter: switched over some Push/Pop instructions, did a
> fully compliant implementation of LEa (both 16 and 32!), and fixed a couple
> small bugs in the ModRM/Sib encoder regarding EBP as an [index*scale] formation.

### Revision 924

> microVU:
> -fixed rm instructions to work with Jake's emitter changes
> -implemented the case where upper and lower instructions write to same reg at
> once (the lower instruction's result is discarded)
> -implemented more first pass analyzing stuff
> -fixed various bugs...
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> Hope you will make it alive some day...
> BTW... What I have to do to enable that &quot;buggy, laggy, incomplete and all that stuff&quot; microVU recompiler instead of zero's?.. I've uncommented that define in pcsx2config.h, but I can't see any difference in speed or compatability in games I have... The only thing that changes is executable's size... What I did wrong?.. I expected bugs and crashes... :-)
> 
> PC: Nice graph here: http://pics.livejournal.com/eliot_cougar/pic/000bh99y
> 

**[kraka...](https://code.google.com/u/117791922811410217938/)**
> 
> uh, it's still not working at all...
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> eliotfur:
> if you were to enable microVU recs fully now you'd just get a crash or something as soon as you try to run the game.
> its incomplete so nothing works ;p
> 
> its like trying to drive a car with no engine xD
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> Ah!.. I found your ifndef PCSX2_MICROVU_ stuff (with underscore) in two files...
> I've got the crash now, and I'm satisfied... =^.^=
> 
> Good luck and a lot of patience to you in your challenge...

### Revision 925

> Fix Linux again (and again and again and again...)

### Revision 926

> backing up some changes

### Revision 927

> Disabled a VU recompiler option that caused some SPS in Ratchet and Clank and
> didn't actually affect speed.
> Modified VU stalling logic of MR32 and MTIR instructions and modified FDIV
> stalling.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Actually it brings slow downs in MGS3 for example, is there anyway to fix it with rec enabled
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Sorry it was my fault

### Revision 928

> Fixed Gradius V, had to destroy the templates arcum did a bit to get it to work
> without ape escape crashing (sorry mate lol.  Took out my V3_# discovery, ape
> escape is getting spikey now, so ill just remove it.  Also altered V2_# to work
> slightly different incase the packet starts on the Y vector, it now wont suffer
> underrunning (possible bad data)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That's all right, I know how delicate that area of code is. If you send me a dump of Gradius V, I'll see if I can clean it up without breaking Gradius V during the weekend...
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> Something to note :
> r900 to r911 (inclusive) had the loading screen of outlaw tennis fixed, before r900 and in r912 and up (this revision inclusive) - the screen has one of the loading box's corners in a different place.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> Can you put a dump up somewhere for me Nneeve? either post me a link on the forum or put it on here, either way :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And if you could pass that along to me as well, that'd be great. I'm starting a collection. :)
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> Dump: http://senduit.com/54aaec
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> fixed it, dont know HOW r900 to r911 fixed it, wasnt even in that file! lol
> 
> anyhow ill update in a bit

### Revision 929

> LilyPad:  Small/large motor defaults should work for most devices, when creating
> new effect bindings.
> 
> Keyboard queue fixed up a bit, mainly to favor escape down when PCSX2 is dying.
> 
> Fix for ignore bindings being swapped with the swap pad bindings buttons.
> 
> Updated version number, thinking of releasing soon.  No known bugs, not that
> much more to do.

### Revision 930

> LilyPad:  Debug line removed.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> No, the last updated did not magically give anyone an invisible XBox 360 controller, contrary to what the device list showed.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> xD

### Revision 931

> More Vif Unpacking cleanup. (And probably not the last of it.)

### Revision 932

> [No log message]
> 

**[drkIIRaziel](https://code.google.com/u/drkIIRaziel/)**
> 
> Gota love how the log message got lost in the way eh ?
> ------------------------------------------------------
> branched for vtlb-rewrite code merge.This is not a rewrite of vtlb, its support for vtlb to rewrite the code on the fly.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Interesting feature, but I could not imagine where could it be used. Maybe you've got an example?
> 

**[drkIIRaziel](https://code.google.com/u/drkIIRaziel/)**
> 
> This will be only for windows ...

### Revision 933

> Fixed Outlaw Tennis error on the loading bar, as a strange side effect, this
> fixes the missing textures in Crash N Burn too.  What is more annoying is this
> code use to be in the emulator ages ago (before processing skipping) and it was
> removed as we didn't think it actually had a use! :D
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> I hoped this commit fixed missing textures in &quot;Crash: Mind Over Mutant&quot; too... Seems that it's not... (r942)

### Revision 934

> --This breaks linux.
> --Basic vtlb code rewrite for full mapping using exceptions
> --This is buggy &amp; leaks ram for now
> 

**[drkIIRaziel](https://code.google.com/u/drkIIRaziel/)**
> 
> Also, P will reset the dynarec cache.
> It has been reported it randomly generates cookies, but i'm not too sure about that
> 

**[trigunflame](https://code.google.com/u/trigunflame/)**
> 
> nice
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> It seems like EVERY more or less important part of a code will be rewritten from scratch. wxgui, VU, the interpreter, vtlb, EERec...
> Playground merging was best event in project history!

### Revision 935

> The last changes to clean up Vif wouldn't have worked in some situations, tried
> to rearrange it and space things out and skipping unnecessary checks
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Fixes Tekken5 and seems to be a good bit faster, too ;)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yep. Nice work optimising things. I was going to work on that after my last commit, but was too tired...
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> make sure you get r937, i missed some rather important code.. lol

### Revision 936

> --No longer uses 2 hacks/buffers, it just stores the info needed to generate the
> memops directly on the code
> 

**[Romanyun...](https://code.google.com/u/100304478994871298977/)**
> 
> Good work!

### Revision 937

> Slap my wrists for the silliest error ever :p only thing that gave it away was
> the sirens on top of the heads in Ape Escape 3 had no light lol
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, that would make a difference... :)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> so will the next commit lol

### Revision 938

> last silly mistake, promise :P
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> As long as I get equal chances to break Vif in silly ways... :)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> of course :p

### Revision 939

> Yes, more Vif work. writeX, writeY, writeZ, and writeW are all merged into one
> function.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> GJ, might be worth setting the rowreg back only when its added to tho, no point in it setting it every time :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Good point. My original design for the function turned r0-r3 &amp; c0-c3 into arrays, and after deciding that wasn't going to work, I had to improvise a bit...

### Revision 940

> More unpack changes, tried to simplify a few sums a bit when processing skipping
> and a few other misc bits
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Looks good. Shame 0xC does something different in that first case statement. Otherwise, I'd pull
> vif-&gt;tag.addr += (size / unpack-&gt;gsize) * 16;
> 
> out of it, and make the case statement only happen in the developer build...
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> well i was going to make them all do that, as C will come out with the same result if i use the complex equasion or the simple one, but i chose speed over cleanness
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Understandable...

### Revision 941

> A few tweaks to the unpacking code. _UNPACKPart isn't really neccessary anymore,
> and optimised writeXYZW a little.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> These last unpack changes are starting to make a real difference in speed.
> Keep doing these ;)
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> But please check Tekken5 from time to time, too!
> This is the second time it breaks due to vif unpack changes :p
> 
> http://img3.imagebanana.com/view/rzerym0v/Unbenannt.jpg
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Not sure how many more optimisations there are to be made here, but we'll see. :)
> 
> As far as Tekken 5, do you have a dump with the issue?
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Nope, sorry.
> Tekken5 dumps are hard to make, since the opponents are random.
> 
> Refraction has this game though, and since you're both coding on this part of the emu atm, maybe he can fix it?
> We'll see i guess :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, he fixed the last one, so he'll probably be able to fix this one too.
> 
> And my collection of games is heavily RPG-oriented, so I don't have Tekken around...
> 
> Looks like Vif.cpp now has about 200 less lines then when I started the unpacking cleanups, too, which is always nice.
> 
> BTW, did Tekken 5 break on this revision, or one of the earlier ones?
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> This one, I'm fairly sure.
> Didn't do a full test, but it's either this or the const one (rev942).
> Heavy SPS and stuff make me think it's this here ;)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Probably. You might try changing:
> dest = setVifRowRegs(offnum, vifRowReg + data);
> 
> to:
> vifRowReg += data;
> dest = vifRowReg;
> setVifRowRegs(offnum, vifRowReg);
> 
> or:
> dest = getVifColRegs((_vif-&gt;cl &gt; 2) ? 3 : _vif-&gt;cl);
> 
> to
> 
> if (_vif-&gt;cl &gt; 2)
> dest = getVifColRegs(3);
> else
> dest = getVifColRegs(_vif-&gt;cl);
> 
> The other changes would be harder to check...
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> This causes SPS in Tekken5
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Read the conversation right above your comment.

### Revision 942

> Take care of  Issue 139 .

### Revision 943

> GSdx: this should probably fix taking snapshots with dx9, also upped the version
> to .15, since the revision number has passed what the last release still had
> from the old repository.
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> CComPtr&lt;IDirect3DResource9&gt; res = m_surface;
> 
> if(CComQIPtr&lt;IDirect3DSurface9&gt; surface = res)
> {
> ...
> }
> 
> operator = calls QueryInterface (for IDirect3DSurface9) on res, but that returns NULL...
> 
> D3D objects were always a bit broken, COM-wise.
> 

**[BrunOzMendes](https://code.google.com/u/BrunOzMendes/)**
> 
> broke tekken 5
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Nope, Tekken5 broke earlier. Please test a bit better before reporting breakage.
> You guys make us work uselessly with these false reports!
> 

**[DantePi...](https://code.google.com/u/118230273453543648993/)**
> 
> 2ozzymendes@bol.com.br
> And anything that on old gsdx the problem remains? Think at a leisure
> 
> 2gabest11
> Where a fix for gow2?
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> ozzymendes@bol.com.br T5 is not caused by gsdx
> Gabest, i'm just interesting i've uplosded GoW2 without green, is it helpfull to solve the problem?
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> can't fix gow2, not just the green overlay is the problem, much earlier at the beginning of the frame it clears the z buffer by setting it as the render target and painting it black, that will never work in d3d.
> 

**[benc...](https://code.google.com/u/102813549368272150298/)**
> 
> Fix for GOW2.
> 
> Index: plugins/GSdx/GSState.cpp
> ===================================================================
> --- plugins/GSdx/GSState.cpp
> 
> if(GSUtil::HasSharedBits(fi.FBP, fi.FPSM, fi.TBP0, fi.TPSM))
> {
> //skip = 1;
> skip = 3;
> }
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> but what about half of the missing geometry because of the uncleared z buffer?
> 
> http://guliverkli.sf.net/gow2sw.jpg
> http://guliverkli.sf.net/gow2hw.jpg
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Wasn't GoW1 suffered same problem before it was fixed or it was just green?
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Anyway if change second part of GoWfix code
> else if(fi.FBP ==0x0000 &amp;&amp; fi.FPSM ==smth &amp;&amp; fi.TBP0 ==0x0000 &amp;&amp; fi.TPSM ==smth)
> {
> skip = 1;
> }
> to
> else if(GSUtil::HasSharedBits(fi.FBP, fi.FPSM, fi.TBP0, fi.TPSM))
> {
> skip = 3;
> }
> background textures this srange wall sometimes will go out it makes other bugs but it much more chances to complete game in HW now *i almost complete game with this code*
> smth = just don't remember what was writeh there

### Revision 944

> Fix for one small bug, doesnt fix tekken 5 tho :(
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Now that's interesting.
> 
> This mistake dates back to the last commit that you fixed Tekken 5 on. :)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> yeh, i fixed it, then you missed it again when you did your changes, so i put it in again :P

### Revision 945

> Why this broke Tekken 5 i don't know! (answers on a postcard) anyhow, fixed :)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> The only explination i have is the double break caused by jNODEFAULT was causing some of the while loops (like on UNPACK_V4) to break before they had actually written any data.  Tekken tends to mask everything but say Y, so it'll go to write X, break (because its masked) not write anything else.
> 
> Other than that, im baffled
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Well, that's the last thing I would have expected to break it.
> 
> Wonder what the value of n is in Tekken?
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> back to normall again)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Or I suppose it could be the double breaks. That's bizzarre, though.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> I think the problem is the double breaks, some how it confused the compiler with the while loops we've used while it &quot;optimized&quot; the code.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> You're probably right. If it was an issue with n, it should have asserted, not just looked bad...

### Revision 946

> Fixed recently discovered bug from VIF which could have potentially happened
> anywhere jNODEFAULT is used (nobody noticed lol)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Probably a good idea, since break seems to be used before jNO_DEFAULT in 90% on the code...
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> Tekken 5 back to normal, thanx :)

### Revision 947

> Fixed alignment problems noticed in Digital Devil Saga
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> OMG, no more ghosting! Thanks a lot Ref. ;)

### Revision 948

> microVU:
> - added microVU_Execution.inl
> - dispatcher stuff is now recompiled with pcsx2's emitter instead of using
> inline asm, its cleaner than inline asm and its more portable since the asm
> won't have to be ported to GCC.
> - lots of first-pass implementation for lower opcodes
> - implemented documented branch behavior (first pass stuff only)
> Note: theres some undocumented stuff branches do according to Nneeve's tests,
> but i won't implement those for now since 99% of games shouldn't need it, and
> according to the tests, the behavior seems kind-of random/erratic.

### Revision 949

> forgot to add microVU_Execution.inl in the last commit xD
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> This commit made a new linux issue, and the strange one, Drakan the Ancient gates start to freeze at random points. I was unable to obtain this issue on windows, and no other game was touched yet, so I still searching the correct testcase.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> This was a microVU commit: no active code currently. Last commit that could have affected things would have been 947...

### Revision 950

> GSdx: GoW2 fix, 16 bit drawing that caused the green overlay is skipped
> (character shadow)
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> As always, since it's based on one single .gs, there might be other parts of the game that still have errors.
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Thanks a lot Gabest.
> I wish I knew how to program this.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Thanks Gabest, i think  issue 30  can be closed now
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> Nopes, it's a CRC fix again ;( Only NTSC games affected ;(
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Yea, the Green screen it's there in Pal version.
> 

**[MadRabbi...](https://code.google.com/u/115811952857174193111/)**
> 
> SCES_54206 CRC=44A8A22A include, but not working.

### Revision 951

> --BTS r/m+r added for emitter
> --Uses BTS + bit arrays for manual block tracking, instead of full
> invalidation.It makes some games much much faster and doesn't seem to affect he
> rest (still, testing is needed).Okami that uses some sort of SMC works .. but
> i'm sure there are some bugs left in it
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Speeds up FFX from 300 to 400fps, dragon quest 8 menus are 10% faster.
> Seems to slow down all the other games a bit though :p
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> How much slow ?
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Scratch the getting slower part. I forgot that 912 is quite slow to begin with :p
> 
> Also: Kingdom Hearts 2 and Odin Sphere got a good bit faster (20% for odin sphere!)
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Finding more games that speed up :)
> 
> One game got slower though, and thats suikoden5.
> It was the worst case example for the old tlb build, vm beeing 100% faster in menus.
> The game used to hammer the exception filter. I bet it still does that..
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> nice work and good news
> rama, I think you only have one game: tekken 5 :P
> 

**[ny11...](https://code.google.com/u/102796033548098187695/)**
> 
> I was excited to test this,but it broke Virtua Fighter 4 Evolution.
> 
> this is my 1st comment btw
> 
> =)
> 

**[GREGORIO...](https://code.google.com/u/111265943508256169634/)**
> 
> There are some sps in Resident evil 4 Pal in latest build,i think it's because of this changes
> 

**[xat...](https://code.google.com/u/100479285559259186124/)**
> 
> Odin Sphere's faster though there's still a massive slowdown during blended particles  (i.e. very end of the intro). Probably gsdx related though?
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> Gregorio: These changes arent even part of the main branch.
> 

**[hrydg...](https://code.google.com/u/105017628911303550054/)**
> 
> BTS? Isn't that one of those old clunky instructions that run on microcode, far outside the fast path of modern CPUs?
> 

**[hrydg...](https://code.google.com/u/105017628911303550054/)**
> 
> scratch that comment. it's fast in its reg to reg form, on Core2 at least.

### Revision 952

> GSdx: GoW2 fix #2, pal version this time
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Hah ! You're the man ! You're the man ! Thanks a bunch ! :D
> 

**[darrenk...](https://code.google.com/u/104907189480375429764/)**
> 
> Outstanding, Gabest!  Any chance you could take a look at  issue 23  so we could actually finish GOW1?  ;-)
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> Is that a gsdx issue? How could I repro it without actually playing it through? At what point of the game does it happen?
> 

**[darrenk...](https://code.google.com/u/104907189480375429764/)**
> 
> Not sure, but if the posts in  issue 23  are any indication it definitely sounds like it's related to gsdx.  See details in  issue 23 .  Someone posted a block dump there if it helps.
> 
> It happens immediately prior to the final battle with Aries and makes completing it impossible.  Shame too, since everything right up to that point works just fine.

### Revision 953

> more microVU stuff...

### Revision 954

> Fixed bug from  Issue 144 .
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> all your commits is one same file :P
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> thats because im workign on the same file and this gives good bug tracability
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> Good job, as usual :) Thumbs up! I hope that VP2 will be playable soon :P

### Revision 955

> Optimized and split up the unpack call a bit so less checks are being run,
> should bring an overall speed increase.  Also got rid of some duplicate pointer
> rubbish which was all over the place.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> You missed a _vifCol[1], and it's not affecting things. In fact, searching, I don't see anywhere vifCol is being used. :)
> 
> Except aVif.asm, anyways, and since none of the variables were changed there, I'm assuming that code is dead.
> 
> [1] Vif.h, line 87.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> dont know if its used or not, youre rigth tho i did miss it :P but it was never allocated to in vif anywhere, so i presumed it was done elsewhere if it is used
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> second thoughts, some how much find and replace in entire solution just missed it :O
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Well, I just deleted where vifCol is defined and the extern, and the compiler didn't complain at all and everything ran. I'd presume it's unused, and can be gotten rid of. I sertainly didn't see any uses when I did a search on the whole project...
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> possibly none then :P

### Revision 956

> Look over there! A THREE HEADED MONKEY!
> 

**[regi...](https://code.google.com/u/110008102720367761518/)**
> 
> Guybrush Threepwood :D
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> Oo this is the second biggest monkey head i've ever seen XD
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> Haha :) Cool
> 

**[ny11...](https://code.google.com/u/102796033548098187695/)**
> 
> A bit faster and virtua fighter 4 evo works again.
> 
> =D
> 
> Thanks
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Haven't you used that commit comment before?
> 
> Not that I'll ever object to Monkey Island. I'm probably one of the only people that's downloaded the ScummVm ps2 port, and tried running it on pcsx2... :)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> hey it worked the first time, didnt think itd hurt trying the same comment twice :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, that's true...
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Wow, it's again! :P
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> Oh you commit code like a dairy farmer.
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> Three headed even lol
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> gabest11: how appropriate, you code like a cow!
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> I'm shaking, I'm shaking
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> I'm rubber, you're glue!
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Wow, you're good enough to fight the Sourcemaster!
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> Have i passed the three compilers?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Let's see... Visual C++, GCC, and ICC.
> 
> I know this commit passes the first two; not sure on the third. :)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> oh bum :(

### Revision 957

> --updated to r956
> --uses test8 instead of test32 when possible
> --exception handling checks are a bit more strict

### Revision 958

> resolves  Issue 143  Altered Beast
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> don't you need rest ??
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> rest is for the weak :p
> 

**[luizhgar...](https://code.google.com/u/101547750179640616288/)**
> 
> refraction is not human, that's why &quot;it&quot; doesn't rest. Just kidding, awesome job!
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Hey Refraction, since you are on a rampage, take a look at  issue 152 . See if you can do anything about it man. :) Thanks my man. Keep up drinking the energetics :D
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> dhalaila: Not with that amount of information no :P when did it break, did it ever work, what revision did it break on (if known) and a blockdump, all this info would be useful

### Revision 959

> microVU: fried my brain with some very-complex VU flag-handling logic/algorithms
> (hopefully they work as expected)
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> hmm, seems they still need some work...

### Revision 960

> microVU: more flag stuff (div/sqrt/rsqrt flags set at proper time)
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> forgot to report that 956 broke Castlevania: Curse of Darkness at the save points. Is that fixed here?
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> cottonvibes' changes will never fix anygame unless he ( or she :P ) release  microVU
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> He.
> He is HE :)
> http://www.blogger.com/profile/15542648017139504620

### Revision 961

> Fix for MGS3 corruption from r955, i don't know why but where vifRegs was set
> previously, it was completely ignored, regardless of the fact the code has run
> through there before doing anything else O_o
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Wow that was fast i just want to report and you already fixed it, thanks
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Damn you're unstopeable :D. Hey Ref, I posted the block dump you asked for  issue 152 .
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> Have you tried Castlevania Curse Of Darknes break at the save points? Just wondering :)
> 

**[AzNLuC...](https://code.google.com/u/108467573519224843547/)**
> 
> amazing work !

### Revision 962

> GSdx: GoW2, try #3
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Junrgao, are you the Positive man ? Heheh.. Huh... What this revision does for GOW2 ??
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> you try delete the gsdx directory and re-download the code, maybe the revision number is correct. I don't care the revision number and only pay attention to the changes :P
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> He changed skip from 30 to 29, I really don't know why he did it, but it should fix something
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> http://forums.pcsx2.net/thread-3031-post-39743.html#pid39743
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> This fix works for my NTSC version but someone told me that PAL still requires 30
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Pal's fine now

### Revision 963

> SPU2-X:
> Worked on savestate support a bit. It now remembers an update timing variable
> more (could fix a few crashes).
> This increases the savestate version though, so make sure you have a memory card
> save ready before upgrading!
> 
> Also implemented a way of delaying audio output after loading states. This masks
> the ugly noise that some games produce directly after loading, keeping your
> valuable speakers intact :p
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Btw, if for some reason you want to keep using your older savestates...
> static const u32 SAVE_VERSION = 0x0005; &lt;&lt; change it back to 0x0004.
> 
> It will most likely work still :p

### Revision 964

> Added a check to to clear QWC register if the upper 16bits are set. This fixes
> most of the broken backgrounds in movies.
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> Grande pibe!!! Igual el commit groso es el otro :P

### Revision 965

> Added a check to to clear QWC register if the upper 16bits are set. This fixes
> most of the broken backgrounds in movies.
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Hmmm nice... Does that means it fixes movies like this one?
> 
> http://img25.imageshack.us/img25/56/dq8001.jpg
> 

**[pcsx2gu...](https://code.google.com/u/115712576769862784808/)**
> 
> Fixed Star Ocean 3 videos :)
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Awesome ;)
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Yep, Tri-Ace games fmv got fixed. GUST games split backgrounds as well.
> Great stuff :)
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> You really see movie? I saw only first several frames of staring video of SO3, and then it seems FMV's freeze (but start button is working).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Beautiful. I had Windows up for something else, and probably won't have time to reboot and look at it in Linux tonight (I just got home, and I'm getting ready for bed), but the opening movie in Star Ocean looks shaky but is there (past a few frames), and spots that I know had split screens in Atelier Iris 1 &amp; 3 &amp; Mana Khemia all look normal. ( The Atelier Iris 1 tutorial, for example, or Mana Khemia's opening screen)
> 
> Looked a little odd to me, actually, because I've gotten so used to how it looks broken. :)
> 
> I even tried Star Ocean in the Windows version of ZZ OGL, with no issues....
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> On the FMV, at least.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Yep, tri-ace fmv all work now.
> I've had them working to some extend with a hack, but that one would freeze somewhere around half of the intro fmv.
> At this spot this version here continues, but it has a fraction of garbage.

### Revision 966

> microVU: changed flag handling algorithms some more...

### Revision 967

> microVU: minor changes...
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> :) BTW the graphical bug in VF4 evo in their life bars is gone under DX10 :) Great stuff...!
> 

**[pcsx2gu...](https://code.google.com/u/115712576769862784808/)**
> 
> You do realize that microVU is not used yet so these changes you are reporting are not due to these microVU commits right? :P
> 

**[trigunflame](https://code.google.com/u/trigunflame/)**
> 
> Exactly. ^

### Revision 968

> SPU2-X:
> Small cleanup and made it a bit faster.

### Revision 969

> fixed a minor bug from saqib's earlier commit

### Revision 970

> microVU: bug fixes on some flag handling stuff.

### Revision 971

> Many Emitter updates:
> * added implementations for MOV and Shift instructions (SHL, SHR, ROL, ROR,
> etc).
> * Improved compilation optimization considerably, by improving inlining
> selection in cases where constant propagation can be resolved reliably.
> * Moved lots of code around, so that the new emitter and the legacy emitter are
> more clearly separated; and renamed some vars.
> * Changed recompilers to initialize the recBlocks array to 0xcc instead of 0xcd
> (fills the blocks with the single-byte instruction INT3, which fixes the
> misalignment mess that would sometimes happen when using disasm views on the
> RecBlocks contents).
> * Switched back to /O2 (Optimize for Speed) instead of /Ox, since MSVC (for me)
> generally fails to optimize Thread-Local storage in /Ox mode.
> 

**[xat...](https://code.google.com/u/100479285559259186124/)**
> 
> What are the emitters for in terms of their placement in ps2 emulation?
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> xatnys:  https://code.google.com/p/pcsx2/wiki/RevisionReviewEtiquette
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> I dont see what was wrong with his question. He was asking where on an actual ps2 those emitters were used (or thats how I interpreted his question anyway). Which isn`t a insulting question, but one of curiosity.
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> pcsx2 'recompiles' the ps2's code into x86 code your PC can read.
> 
> the emitter is a bunch of functions that are used to write the x86 code that your PC will read.
> 
> so basically, the nicer the emitter is, the nicer it is to write new rec-code.
> there are also some optimizations you can do at the emitter-level to speed stuff up, but mostly the change will just be for cleaner/nicer code.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Maybe it would be better to drop Linux build? Because this update got all bunch of c++ stuff, that gcc does not like: uninitialized constants, extern declaration of variables after usage, well, if it compilled under VS, that I am an elephant.
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> hockl:  It's irrelevant, idle curiousity that serves no real purpose here.  As the page says, this is not a forum.  Intended for useful comments on individual revisions for the devs, not idle questions of end users.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Arcum42: If you have some complex errors, please post them to a new issue.  I'll help resolve them from there.  I had to do some code juggling to get MSVC to optimize things in an intelligent manner, and I'd like to retain that if possible, which means moving code around to fix GCC needs to be done with some measure of forethought.
> 
> Maybe this would be a good time for me to try that ubuntu-under-windows thing so I can do some GCC compilations.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Haven't had a chance to test it yet, and I've got to fix up my copy of X Windows a bit before compiling, because I messed up a few config files during an update. Think I just need to tell it what windows manager to use again, though.
> 
> And it looks like Zeydlitz already has the neccessary changes in  issue 156 , so I'd look at that, and we'll use that issue for the moment...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Got X Windows working. Since I updated the nvidia drivers doing that, I'm getting my 32 bit chroot in sync before looking at compilating issues, though.

### Revision 972

> microVU: more flag &quot;stuff&quot; xD
> 
> &lt;JakeStine&gt;cotton: your commits always contain &quot;stuff&quot;
> &lt;JakeStine&gt;I think you should rename one of your files to &quot;microVU_stuff&quot;
> &lt;Dwarg&gt;And maybe others called &quot;microVU_junk&quot; and &quot;microVU_crap&quot;
> &lt;Dwarg&gt;Then you could be much clearer
> &lt;Dwarg&gt;&quot;Fixed some junk, broke some crap, added some stuff....&quot;
> &lt;JakeStine&gt;lol
> &lt;cotton&gt;lol
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> lol :)
> 

**[nickolas...](https://code.google.com/u/110652237004193081318/)**
> 
> Ha ha ha ha!!!
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> hahaha :D
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> if the prophet doesn't want to come to the mountain....
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> kabooz: what does that mean? :p
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> cotton: there is a saying &quot;if the prophet doesn't come to the mountain, the mountain has to come to the prophet&quot;
> 
> meaning if you have not the enviroment to play minigolf for example, then just create it yourself XD
> 
> basically what jake and chickenliver proposed XD
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> ah and the saying is based on moses climbing the mountain sinai
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> i see, i hadn't heard that saying before ;p

### Revision 973

> got the okay from Saqib to delete the obsolete pcsx2v2 branch (old attempt to
> convert pcsx2 to c++)

### Revision 974

> Fixed a bug in the Emitter the caused the VU1 to screw up a bit (bad gfx and
> freezeups and stuff).  Also: Resolved some GCC/C++ troubles.
> 

**[Xeli...](https://code.google.com/u/111226943598339957997/)**
> 
> I'm wondering, all these emitter updates as of late, are they for improving the quality of the emitter's code, improving the quality of the code it generates, or both?

### Revision 975

> LilyPad:  Changed how device updates are handled to be more multithreaded
> friendly.  Mutexes when &quot;read input in GS thread&quot; is disabled removed, as they
> should (hopefully) no longer be needed.  May just ditch the option entirely in
> the future, since enabling it doesn't seem to make much difference, and slows
> things down for some people.

### Revision 976

> Linux: Fix the Makefile.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Is linux compiling ok now?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> It does for me...

### Revision 977

> Port 2 Multitap should be fixed (PCSX2 bug).

### Revision 978

> Cleaned a few things up, and moved a few things around.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> As a dev note, most of the spr0-&gt;qwc = 0; and spr1-&gt;qwc = 0; lines that were removed were removed because the variable in question would already be 0 at that point...

### Revision 979

> Some work on Vif &amp; Hw.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> By the way, all of those labels you changed from numbers to constants is #ifdef'd out (more unused reference code).  Although the 'bad' news is that this particular case of old code is, in fact, no longer useful.  I left it in originally in case the new vtlb versions of hardware (in hwRead.cpp / hwWrite.cpp) were buggy. Seems they're not -- it's been months without problems now, so the old reference code can be removed.
> 
> The old VM code in LoadStore is still useful because we haven't converted *all* load/store functions to recompiled asm, and the VM code is a nice guide for when we want to do that. :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Ah. Noticed the one #ifdef 0, but didn't notice the other. Mainly because I started from the bottom and went up.
> 
> Oh well, suppose I should remove that code before anyone else works on it... :)
> 
> You know, the one problem with having that much reference code in LoadStore, is there's more reference material then code there. It might be easier to work with if it was pulled out of LoadShare into a separate file, so you could see them side by side...

### Revision 980

> Fix compiler warning.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Not that anything uses the return value of this function anyways, but it gives a warning in Windows, and people tend to bug me if I leave compiler warnings that show up in Windows in...
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> I like this crazy commits, where is the iron man Jake and refraction? :P

### Revision 981

> zeroRecs:
> -minor change
> 
> microVU:
> -fixed a lot of various errors
> -partially implemented some clip flag stuff
> -partially implemented some branch/jump stuff
> 

**[haobiao...](https://code.google.com/u/104675952532679223291/)**
> 
> And here comes more &quot;stuff&quot;
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> &gt; zeroRecs:
> &gt; -minor change
> You better spend this time to microVU! ;)

### Revision 982

> Implemented Jmp/Jcc and MOVSX/ZX instructions, and added 'i' prefix to most
> things (will add 'i' to a few more soon -- I think iRegister will be nicer than
> 'x86Register').
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> It will be like iPod, iPhone, iTunes, and so on...
> Apple's marketing make us think that &quot;i&quot; prefix is nice...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I've used &quot;i&quot; prefixes since long long ago actually.  Coders I worked with used to prefix things with i and m to denote intel/x86 vs. motorola/mac specific code back in the 'old' days (1994-1998).  That's kind of ironic when you think about it .. the Mac using an 'i' when to us coders that made it look like an intel.
> 
> But yea it's easy on the eyes.  We tried about every letter in the alphabet, and it came down to either 'x' or 'i' -- and 'i' made more sense. :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Dropping a negative on this commit as a marker that it's causing a regression in Dragon Quest 8 (missing geometry).  I'm pretty sure it has something to do with the LEA instruction optimizations.  I must have goofed the logic up somehow.

### Revision 983

> Add an include so things compile.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> The include is due to using Console in ix86_inlines.inl...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> More of that gcc template parsing weirdness.  That's highly annoying honestly, since C++ isn't really set up to have code in header files (in that it ends up running to interdependency issues because names need to be resolvable on the first pass of compilation), but templates require the code to be in headers.  When GCC demands that things parse sanely, it means I have to spend lots of time including lots of crap headers, and including lots of crap forward declarations, even if they're never actually needed or used. :(
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Well, I don't understand how VS allow you to compile code that have some sort of symbols that was never declared. It's some strange style of programming, really.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> &gt;&gt; It's some strange style of programming, really.
> 
> Yes, it's template style programming.  It's by nature evil hackery, and little more than a slightly more type-safe and backslash free method of using #defines.  That's what templates are, and like #defines, they shouldn't generate syntax errors or external reference errors until you actually try to *use* them.

### Revision 984

> New speed hack mainly targeting 3D geometry.
> 

**[darkvalen21](https://code.google.com/u/darkvalen21@gmail.com/)**
> 
> Works Great with MGS3 and GOW2. Nearly 100%+ speed in some zones
> 

**[Romanyun...](https://code.google.com/u/100304478994871298977/)**
> 
> Awesome speedup. Works very well on FFXII, FFX, Valkyira Profile 2 is playable at fullspeed, Star Ocean 3, and so on.
> 
> Really, Really awesome.
> 
> Keep the good work up.
> 

**[sofunnyc...](https://code.google.com/u/109268042971327818964/)**
> 
> GREAT !
> Works very good with Tales Of The Abyss.
> 

**[Romanyun...](https://code.google.com/u/100304478994871298977/)**
> 
> Well, I only had issues with Tales of the Abyss. Same with Grandia III, too.
> 

**[hilarych...](https://code.google.com/u/113783599676171698868/)**
> 
> Works very good with Captain Tsubasa, Without this options, sometimes framerate will drop to 1xfps... now, mosts of times are around +5x fps :D wow
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> I don't know which svn exactly has caused it but Resident Evil 4 suffers from some light SPS now.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Ami.Mizuno:
> Find out which revision RE4 broke, and a fix for it may come sooner ;)
> 

**[GD.MK...](https://code.google.com/u/111036150234192919360/)**
> 
> DQ8 has been broken since r982.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Confirmed that DQ8 is broken by r982.  I'm looking into it.
> 

**[rodiablo...](https://code.google.com/u/100226718327213712404/)**
> 
> I tested with a few games I have. My setup: E2180 @ 2.8GHz + 9600GT.
> It didn't worked with Xenosaga,breaks it completely, unfortunately.
> But for my pleasure, Shadow of the Colossus is running at fullspeed All THE TIME with this speed hack ON(sometimes at 100fps or more) on my poor 2.8GHz C2D. I was amazed. The same for God of War.
> 
> Thanks very much for this, sudonim1 and all the PCSX2 team :)
> 

**[ali.bou...](https://code.google.com/u/101340705924362242446/)**
> 
> Won 10+ FPS on Dragon Quest 8, thanks a lot !
> 

**[jasperk...](https://code.google.com/u/102207869034810653480/)**
> 
> Game Tested: dot hack//gu vol.2
> 
> I think it gives a minor speedup but i have noticed that the fps counter rises but the game is running alot slower except for the music
> 

**[AzNLuC...](https://code.google.com/u/108467573519224843547/)**
> 
> noticable speedup in MGS3, however putting EE 2x speed and using this vu speed hack makes 60FPS but the game speed itself is slow.
> 

**[AzNLuC...](https://code.google.com/u/108467573519224843547/)**
> 
> In GOW, this speed hack makes everything smooth and playable, the only noticable side effect is Kratos keeps flickering (disappears and reappear quickly).
> 

**[haobiao...](https://code.google.com/u/104675952532679223291/)**
> 
> Great speedup in GoW2, magnificent!
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> cpuRegs.cycle += s_TotalVUCycles * Config.VUCycleHack
> 
> only this small change? what's the difference between it and vu skip?
> maybe cov can explain it. :P
> 

**[kimoki...](https://code.google.com/u/101378128949652158326/)**
> 
> No speed up at all, only FPS counter speed up... but games are even slower.
> 

**[AzNLuC...](https://code.google.com/u/108467573519224843547/)**
> 
> turn off your frame limit cap, you should see much faster frames than without the speed hack on. Play around with it.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Speed is the same but but shows higher fps
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> another cycle hack.. this one looks very simple.
> Any compatiblity issues with it?
> 
> i'll check it out when i come home.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> There is no speed but it seems allow to upscale some very though games like MGS3 and SotC
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> That's amazing!!!
> It seems that I can play most of my games even on my laptop now... Awesome... Tested on ECCO the Dolphin... I'll try other games this evening...
> If only FFX will be playable(on my laptop), I will disappear for several weeks...
> 

**[GREGORIO...](https://code.google.com/u/111265943508256169634/)**
> 
> It works very well. If the speed hack skips the frame set it to medium
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> Yes, I noticed that on &quot;high&quot; it skips frames and sound gets desynced... On medium I can't see speed improvements in FFXII for example...
> 
> PS: I think PCSX2 needs benchmark already... Something as simple and basic as writing average FPS in .csv file every 1-5 seconds for example...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> &gt;&gt; PS: I think PCSX2 needs benchmark already... Something as simple and basic as writing average FPS in .csv file every 1-5 seconds for example...
> 
> That's still a questionable feature, since many games increase in fps with speedhacks, but otherwise run slow or choppy due to emulation errors induced by the hack.  For sure, adding benchmarking for speedhacks isn't ideal.
> 
> But I will improve some of our code profiling tools soon (when done with emitter and wxGui and stuff), unless someone else beats me to it. :)  That won't add any fps features tho... it'll just be a per-block profiler for the recs (which will be pretty handy for performance tuning).
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> Nevertheless, it will be possible to compare different builds or different plugin options using the same speedhack options (or no speedhacks at all)...
> But yes, it's a questionable feature...
> 
> Isn't a &quot;per-block profiler&quot; a debug-build-only feature?..
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> s_TotalVUCycles counts how many emulated vu cycles we've spent in the vu recompiled code.
> What we're doing is &quot;stealing&quot; these cycles from the EE, quite simelar to what the sync hacks do.
> 
> This was meant to enhance the sync between ee and vu, but that didn't turn out so well.
> We noticed it's nice as a speedhack though, so here you are, one more cycle hack :p
> 

**[fajar.nu...](https://code.google.com/u/106386014891552373254/)**
> 
> I get to 100FPS from my original 40FPS on God of War using this speedhack. No speed improvement on FF12 though the FPS read got higher.
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> this hack increases speed ONLY if GS part have enough resources. When GSdx set to 2048^2 hack makes everything slower. With 1024^2 - faster. Speedup usually somewere around 20%. Tested with Warriors Orochi 2, Virtua Fighter 4 Evo, Soul Calibur II/III, Tekken 4, Hand of God, SW: The Force unleashed and some other games - everywhere same results.
> So, if you playing with GSdx on 2048^2 (just like me), you'll get no impact.
> 
> BTW, EE sync hack works just the same. No impact if there is not enough resources for GS. Yet no slowdouns usually...
> 

**[sudonim1](https://code.google.com/u/sudonim1/)**
> 
> I've been playing far too much star ocean since adding this, it's a barrier to development.
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> OMMMMMMMMMMGGGGGGGGGGGGZZZZZZZZZZZZZZZ I'M NUMBER 40!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> upfloor, you are 41 :P
> 

**[Romanyun...](https://code.google.com/u/100304478994871298977/)**
> 
> cotton will make r1000 - MicroVU's working, +250% speedup on most games.
> 
> :P
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Or it could be: &quot;Fixed minor typo&quot;. :)
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> good of war is indeed faster, but the characters are flickering.
> GT4 has SPS in the distance and got not speedup,
> 
> very strange in FFX: graphics are slower, even at fullspeed and the music still plays at normal speed.
> 
> KH1: no difference.
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> This speed hack is fantastic!
> On personal test, It work better when your not ussing the VU-SKIP (less onscreen error)
> 

**[chaoski...](https://code.google.com/u/111892248404979122133/)**
> 
> That's great!
> Thanks a lot
> 

**[natso...](https://code.google.com/u/107578283504181072739/)**
> 
> uhhmm, im new here, how should i use these codes on pcsx2 emulator?
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> read the source very loud and imagine you're playing the game... ^_^
> Seriously, try to get Visual Studio 2008 and TortoiseSVN, get the latest source, open it and compile it...
> Maybe it'll be easier to get latest installer, latest SVN binaries of the emulator and plugins, copy one over another and be happy...
> Try to google something like &quot;how to compile things in VS2008&quot;...
> 

**[natso...](https://code.google.com/u/107578283504181072739/)**
> 
> thanks eliotfur!!

### Revision 985

> Added CMOV to the emitter, renamed x86Struct stuff to iStruct, renamed XMMREGS /
> X86REGS / MMXREGS defines to iRegCnt_XMM / iRegCnt_GPR / iRegCnt_MMX, and undid
> a couple u32 optimizations which could have caused unexpected behavior in the
> future, if we ever decided to employ some particularly obscure case of self-
> modifying code.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Hmmm...
> 
> ix86_legacy.cpp:125:1: error: pasting &quot;iMOVSX&quot; and &quot;(&quot; does not give a valid preprocessing token
> ...
> ix86_legacy.cpp:131:1: error: pasting &quot;iMOVZX&quot; and &quot;(&quot; does not give a valid preprocessing token
> 
> I hate trying to decypher defines that create functions. ..
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Will fix in my next commit.
> 
> I don't like those defines either, but they're just there to patch the legacy emitter in to the new one.  Eventually we can delete them, when the legacy emitter is dead (someday...).
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> ... for the record, it's just some extra ## in front of the '(' -- but I'm still busy adding iMUL stuff.  Will commit soon. :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> All right, cool. I've just been in and out of my apartment, and fiddling with other things, so haven't really had time to look at it beyond getting the error message.
> 
> For example, I thought I'd be a good idea to install Wubi on my Windows 7 partition, and see what's necessary to get pcsx2 running on it. I like installing oses in virtualbox and vmware as a bit of a hobby, anyways,so this is just a bit of an extension of that...

### Revision 986

> Emitter:
> * Added MUL/DIV/IMUL/IDIV to the emitter, renamed as UMUL/SMUL respectively (to
> remove ambiguity of the instruction behaviors).
> * Fixed a bug in the shift instruction emitter that would have caused it to
> emit the wrong instruction type (like a SHR instead of a SHL, for example).
> * Added type strictness to the shift instructions that take the CL register as
> a parameter.  Passing anything other than CL will generate compile time errors
> now.
> * Fixed a syntax error in one of the legacy defines.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> The Shift instruction bug may have been what caused missing geometry on DQ8 (although unlikely).  Someone let me know if the DQ8 missing geometry problem persists, and if so we'll create an issue and troubleshoot it further from there.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Ooops!  I forgot to add a file!  Blast it. &gt;_&lt;
> 

**[GD.MK...](https://code.google.com/u/111036150234192919360/)**
> 
> DQ8 still broken by r987。

### Revision 987

> Forgot to add a new file from the last commit... &gt;_&lt;  [ix86_impl_dwshift.h]
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Just because it can be rare occassionally, just thought I'd let you know; Linux currently compiles ...

### Revision 988

> Emitter: fixed a bug in MOVSX/ZX's reg-&gt;reg form [resolves  Issue 159  - missing
> geometry in DQ8], and moved some files around.
> 

**[Romanyun...](https://code.google.com/u/100304478994871298977/)**
> 
> Thanks for the fast fix.

### Revision 989

> Minor bugfix for unpack mode 2
> Fixed split videos in Gradius V
> Fixed Spyro hanging problem in  Issue 112
> Put in a hacky fix for FFX videos into IPU to compensate the spyro fix (which is
> actually correct).
> Implementing unpack overflow protection (Guitar Hero 3 &amp; Toni Hawks Project 8)
> Writing XGKick to a temp buffer before sending to the GS (part of the GH3 / THP8
> fix)
> 
> Note! THP8 and GH3 will STILL crash with any VUrecs on and MTGS on, these must
> all be OFF.  Also use GSDX in software mode with the NLoop hack on for now. Slow
> i know, but it works :P hopefully we can fix the rec side of it soon.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Just as a note:
> #define gif ((DMACh*)&amp;PS2MEM_HW[0xA000])
> 
> in IPU.cpp shouldn't be necessary. A few revisions back, I moved that definition to Memory.h, along with several other definitions involving PS2MEM_HW, mainly because the same definitions were being used in multiple places.
> 
> And Memory.h is in Common.h, so it'd be included in IPU.cpp...
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> yeh but i started on these changes before you did all that messing n didnt realise :P
> 
> you're free to remove it in future commits if you get there before i do
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Figured it was something like that.
> 
> If you haven't removed it when I have a chance to commit, I'll remove it (If I remember at that point).
> 
> Right now, I'm still wrestling with Jakes changes...
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> Note for Tony Hawks Project 8 &amp; Guitar Hero: The Nloop hack tick box must be black! this feature has to be on, else it looks quite bad lol
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> hi,refraction. this revision breaks DQ8's word display.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> yeh ill look at it
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> Issue with DQ8 only effects GSDX, looks fine in ZeroGS

### Revision 990

> Emitter: Implemented INC/DEC/NEG/NOT instructions.  Plus: many code cleanups
> using a better form of template parameter inference.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> We tested the template inference thing on gcc before I used it here, so *hopefully* everything compiles ok on gcc.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Actually, I'm getting:
> ix86.cpp: At global scope:
> ix86.cpp:243: error: uninitialized const 'x86Emitter::iMOV'
> ix86.cpp:262: error: uninitialized const 'x86Emitter::iNOT'
> ix86.cpp:263: error: uninitialized const 'x86Emitter::iNEG'
> ix86.cpp:264: error: uninitialized const 'x86Emitter::iUMUL'
> ix86.cpp:265: error: uninitialized const 'x86Emitter::iUDIV'
> ix86.cpp:266: error: uninitialized const 'x86Emitter::iSDIV'
> 
> Just looking at that right now...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Just noticed that in the maze of compiler warnings before that, the following two errors were in there as well. Not sure if they are from this one, or 988:
> implement/movs.h: In static member function 'static bool x86Emitter::Internal::CMovImpl&lt;ImmType&gt;::Is8BitOperand()':
> implement/movs.h:184: error: 'OperandSize' was not declared in this scope
> implement/movs.h: In static member function 'static void x86Emitter::Internal::CMovImpl&lt;ImmType&gt;::prefix16()':
> implement/movs.h:185: error: 'OperandSize' was not declared in this scope
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Note: these may be easy to fix; I've just barely started looking at them...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I'm down to the latter error, about OperandSize, incidentally.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Ok, r993 takes care of the compilation issues. Though I get a million warnings when compiling now. Most of which would be errors if I hadn't added -fpermissive to the flags a long time ago.
> 
> (Yes, most of the issues we've been running into are when it's in permissive mode, and giving you some slack. Linux wouldn't have survived the C to C++ transition otherwise.)
> 
> The compiler warnings are along this line, in case you're curious:
> ./x86/ix86/implement/group2.h:49: warning: there are no arguments to 'prefix16' that depend on a template parameter, so a declaration of 'prefix16' must be available
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> Is it your ClassDiagram1.cd link in the project file, Jake?.. :-)

### Revision 991

> Fixed  Issue 157
> removed redundant code arcum pointed out I'd committed

### Revision 992

> Look out, the monkey is back
> 

**[regi...](https://code.google.com/u/110008102720367761518/)**
> 
> Holy monkey bladers it's Monkey Island!
> 
> http://www.cs.washington.edu/homes/cmprince/games/monkey_island/chars/monkey.gif
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> Always love it when we know whats going on

### Revision 993

> Here we go again.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> Typo fixes too, excellent sir :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, I like to fix those if I notice them. Unless they are sufficiantly entertaining, anyways... :)

### Revision 994

> Reduce compiler warnings to a more reasonable level in Linux.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> An alternative would have been to make all these functions non-static, and use this-&gt; instead of ImplementationHelper&lt;ImmType&gt;:: , incidentally.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Jesus.  It's like anything that's designed to be useful becomes useless once the full on suckage of the C++ standard is adhered too.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah. Didn't like this commit, really, but the noise from these warnings was drowning out any real warnings. I thought about making them no longer be static, and using this-&gt;, instead, because it'd look better, but I figured I'd let you make that decision.
> 
> What's irritating is that given a choice between adhering to the letter of the standards, and acting like most other compilers do, it seems like gcc's developers will adhere to the standards every time...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yes, GCC plays by &quot;principle&quot; over &quot;practical.&quot;
> 
> The problem is that the C++ standard is developed by monkeys with no real-world experience in programming.  They've proven time and time again that they really have no idea what a programming language should be like.  And so even when they do finally come up with a good idea, they mess it all up by imposing idiotic standards that both complicate the compiler's job and the programmer's job, for no benefit.

### Revision 995

> Added a check to make sure the unpack REALLY overflows, sometimes it can be dead
> on the limit or count the skip, so it doesn't need to break to slower code.

### Revision 996

> Bring the new speed hack to Linux. (I just quickly hacked it in, so I may make
> it look nicer later.)

### Revision 997

> GSdx: reworked the gs transfer function a bit, and removed the nloop hack, which
> does not seem to be necessary anymore.
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> Wasn`t nloop needed for GH3 to work?
> 

**[guhun...](https://code.google.com/u/106354323385788349758/)**
> 
> Because now it's always enabled.
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> Now the NLOOP is enabled by default :)
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> finally, the nloop hack has confused a lot of people.
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> Yes, finally... I don't understand what NLOOP stands for, anyway... I thought it's SQUAREENIX-FIX...
> 
> Gabest, don't you think that &quot;Logarithmic Z&quot; should be enabled by default... All my games have better appearance with that enabled...
> 

**[shagkon](https://code.google.com/u/shagkon@gmail.com/)**
> 
> It shouldn't. It breaks Rumble Roses shadows for example.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> So? make Logarithmic Z the default and have a tick box for the other option, sounds more plausable to me
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> Gabest, Great work. this revision doubled the speed for FF12 on the first teach scene for my old N6600 video card (from 16 to 33, still slow :P). and FF12 other scene increased about 5fps too.
> But DQ8 seems has some issue at save/load frame, lost the word.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> the DQ8's issue is caused by 989 and refraction :P
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> if it is what i think it is, then ive passed it on to gabest to look at cos the reason that happens baffles me as well :P
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> DQ8 issue only effects GSDX, use zerogs if you need to see it
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> This rev. makes the INTC Sync Hack useless.
> On r962 with INTC on Ar Tonelico 3 I get ~150fps,without it 50fps
> On r997 with/without INTC I get 50fps on the same game,same place.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> wow really? considering it has NOTHING to do with it, i cant see how. try turning vsync off?
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> On r962 and INTC disabled I get the same speed as on r997 with or without INTC.
> On r962 with INTC I get ~150fps and without it is 50fps.
> I've never EVER used the vsync option(it's disabled)
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> I've writed about this in the GSdx thread and sorry if I'm double posting with this post but I don't know if its possible to edit my post here.
> 

**[Seinfeld...](https://code.google.com/u/114149533950301482491/)**
> 
> FFXII in the begining of the game i had 37fps is now 60fps, there were much slow down before and after the fight with spaceship, now it only slowdown when spaceship is coming down to atack, Tekken 4 that had slowdown is the last fight, now it only slowdown 1 second on fireworks.
> Grandia 3 got some boost but not that much, in the begining increase between 1-6fps, it still gets as low as 22fps with 3.0Ghz SSSE3 and ati 2600.
> It's still awesome improvement between this one and 0.1.14, on FFXII and Tekken 4 maybe for grandia 3 i really need a better gpu to get better fps.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> INTC stat hack is still working as expected, tested with AR Tonelico.
> Still getting 450fps ingame, which should be enough ;)
> I can also confirm that FF12 got faster with this in 3d, I'd say about 15% plus. Nice work :)
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> Check the GSdx thread,I posted screenshots on Atelier Iris 1,2,3 and Ar Tonelico 1 and 2.
> http://forums.pcsx2.net/thread-3031-post-42136.html#pid42136
> On all of them expect Ar Tonelico 2,the speed differences between r962 and r997 is really huge.
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> expect=&gt;except
> misspell
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> It works now???
> I didn't change anything from the configuration?
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> I restarted my PC and the problem is here again :(

### Revision 998

> Extremely insignificant optimization applied to recADD/ADDI instructions (omg it
> might save a cpu cycle per minutes or something!)
> Also: Reverted the addition of the ImplementationHelper&lt;&gt; class, since it failed
> miserably under GCC. -_-
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That'll work...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> yeah, it's more readable this way.  And same amount of copy/paste in either case.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> who will be the 1000th commit :P
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> ~&gt; it might save a cpu cycle per minutes or something!
> It'll be alot if we play game for many hours, lol
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> Yeah, 1000 is coming. Or it will be PCSX2 0.9.7
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> I guess after cov complete the micro VU stuff, and Jake complete the new GUI and IPU stuff, 0.9.7 will be released :P
> 

**[nexxus86](https://code.google.com/u/nexxus86@gmail.com/)**
> 
> i think 0.9.7 will come when the microVU's are finished and lot of beta tests has been made.
> I see a lot of work coming for us.
> 

**[kraka...](https://code.google.com/u/117791922811410217938/)**
> 
> Let me KINDLY remind you that comments on svn should be more or less useful, unless done by project members. Yeah tough luck, the world is unjust like that.
> 
> KINDLY. For now.

### Revision 999

> -Scaled back the EE load/store cycle count to the theoretical minimum of 1
> cycle. (Fixes Digital Devil Saga PAL fmv)
> -Added a safety to the VU cycle stealing hack, so it doesn't go berserk :p
> 
> Note:
> Due to the changed cycle count a lot of games will get &quot;slower&quot;.
> Especially FMV will be affected.
> This is unfortunate, but correct emulation comes first.
> You can however enable the ee sync speedhacks, as they're more stable now as
> well.
> This can bring back the lost speed.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> ee cycle *2 works for Fatal Frame now :P
> 

**[malo.sa...](https://code.google.com/u/114805777212564105655/)**
> 
> can't you add this modification as an optional gamefix ?
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> &gt;&gt; can't you add this modification as an optional gamefix ?
> 
> Yes, it's optional.  Enable the X1.5 speed hack, and it'll behave roughly like the old cycle rates.  Problem solved.
> 
> The problem is that the EE's average load instruction is pretty much 1 or 1.2 cycles per (stores may average slightly higher on the EE, but it's very subjective based on code being run).  Thus the load store cycle rates up to now were essentially speed hacks of their own.
> 

**[malo.sa...](https://code.google.com/u/114805777212564105655/)**
> 
> &gt;&gt;The problem is that the EE's average load instruction is pretty much 1 or 1.2 cycles per (stores may average slightly higher on the EE, but it's very subjective based on code being run).  Thus the load store cycle rates up to now were essentially speed hacks of their own.
> 
> Did not yet catch a word :) but I think it is one again the time to thanks you a lot guys for your great and amazing work
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> A lot slower now maybe make this commit optional like Jake said?
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> But it surely much more like the real not skipy like previous even with hack
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Autor:
> Read Jakes comment again, THIS is the correct behaviour.
> You have the option to enable hacks and bring back the lost speed however.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> After some test i realized it too, Thanks rama, this carries games right way
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> I saw you low down 22 to 8 and 28 to 8 if i increase it a little does it bring more speed without safety loss?
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> &quot;Safety&quot; is lost as soon as you change any of these values.
> Consider them all as possible speedhacks.
> The EE sync hacks basically multiply these values.

### Revision 1000

> Commented out my bodge to XGKick on the VU interpreter, Gabest has now solved
> this issue in his latest gsdx build.  Happy 1000th commit :)
> 

**[jasperk...](https://code.google.com/u/102207869034810653480/)**
> 
> Well done on reaching r1000 :D
> 
> Can you remove the lines now that they are not needed anymore?
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Hooray!!! 1000th rev!!!
> 

**[song...](https://code.google.com/u/105641854991209654115/)**
> 
> Gratz on 1000th rev :D !!!
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> im leaving them there for testing purposes
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Sorry, but what was this issue about?
> 

**[Xeli...](https://code.google.com/u/111226943598339957997/)**
> 
> Kudos on the 1000!
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> VU memory wrapping on an xgkick. a kick can start at say 0x3fc0 and end at 0x0100, but obviously without decoding the giftag we dont know that, so the gs plugin needs to wrap around
> 

**[eliotfur](https://code.google.com/u/eliotfur/)**
> 
> Long live the King... errr... I mean developers...
> 

**[zfwzelda](https://code.google.com/u/zfwzelda@gmail.com/)**
> 
> Great job on reaching r1000;hope to be perfect in next 1000.

### Revision 1001

> Emitter: Added BTS/SETcc/TEST instructions.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Guess Linux must have been broken since this commit, and I hadn't noticed. Oh well. The section giving me issues is in bittest.h, this code:
> static __emitinline void Emit( void* bitbase, const iRegister&lt;ImmType&gt;&amp; bitoffset )
> {
> prefix16();
> iWrite&lt;u8&gt;( 0x0f );
> iWrite&lt;u8&gt;( 0xa3 | (InstType &lt;&lt; 2) );
> iWriteDisp( bitoffset.Id, bitbase.Id );
> }
> Gives the error:
> error: request for member 'Id' in 'bitbase', which is of non-class type 'void*'
> 
> I'm assuming because it doesn't know if bitbase has a member named Id or not, due to it being (void *), though I could be misreading it...

### Revision 1002

> Fixes a mistake that I made in r927. Fixes regression  issue 158
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> Thanks for this fix, was gonna check which svn causes it but seems another person did so thanks to him too. :p

### Revision 1003

> microVU: mostly block-linking/execution stuff...

### Revision 1004

> LilyPad: fixed a crash under remote desktop, GetRawInputDeviceInfo may return
> -1, the buffer size it wants is around a megabyte and gets filled with junk,
> just ignoring it seems fine.

### Revision 1005

> GSdx: adapted to ref's changes to the image transfer, it was a bug in GSdx but
> not triggered by the old way, also the data overflow is now ignored, no idea
> what it may cause, look out for missing or fixed textures.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> nice one :)

### Revision 1006

> GSdx:  Issue 149  (GoW2 crc) and removed the dx9 flag to enable tv-out, which
> might have been the cause for limited fps in recent revisions.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> Oh, you commits code like refraction now :P
> 
> Hi, Gabest. would you please look at the white dot issue for fatal frame. (it exists for a long long time)
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> Make an issue thingo for it.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Gabest maybe you add one more CRC for ICO in with next commit
> CRC=7ACF7E03

### Revision 1007

> Regression fix for GT4, crashes presumably due to the zero division on this
> check
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yeah gotta hate those division by zeros on out-of-order conditional checks.  I've fallen prey to a few of those myself in the past.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> little bugger arent they :P

### Revision 1008

> Resolved  Issue 165  so the scratchpad syncs with the MFIFO drain (this was the
> cause of the Tekken issue).  and some other misc tweaks for unpack errors n such
> 

**[GD.MK...](https://code.google.com/u/111036150234192919360/)**
> 
> Tekken 5 got black screen before battle.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> you mean the point between the loading screen and going ingame? wow really? :P
> 

**[GD.MK...](https://code.google.com/u/111036150234192919360/)**
> 
> Yes，after the loading screen can only hear sound and see nothing，you can press X or start going ingame.but everthing appear when you ingame.
> 

**[archer.mac](https://code.google.com/u/archer.mac@gmail.com/)**
> 
> Confirming :(
> Menus in Tekken 5 give a black screen now, but if you blindly navigate and start a fight it'll work and you can play and see everything.
> The &quot;loading Tekken 5 data&quot; , &quot;load complete&quot; and mem card check messages displayed at startup aren't there either,just the colored info boxes without the actual text.Man this game is picky...
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> okay ill look in to it

### Revision 1009

> more microVU &quot;stuff&quot;
> 
> &lt;gigaherz&gt;if the commit log has &quot;stuff&quot; in it, it's vu work from cotton
> 

**[keb...](https://code.google.com/u/106592800872816937644/)**
> 
> i'm curious, if you could measure the work needed to make the microVU &quot;stuff&quot;, what percentage is already done?
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> over 90% is done, but getting it to run games nicely is the hardest part!
> (because the bugs can be anywhere, so 1 typo can make 99% of games not work. and it can take days finding that 1 typo)
> 

**[jasperk...](https://code.google.com/u/102207869034810653480/)**
> 
> Keep it up cottenvibes we are all rooting for you :D
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> w00t over 90% done. I like how structured and well documented the code is. Hopefully it will offer a decent advantage over the old code in both terms of compability and performance, otherwise... think of all the damn work made for nothing, that thought would drive me crazy lol.

### Revision 1010

> Tagged current revision of iMMI.cpp, as it's the last one that will have all the
> legacy x86/mmx implementations (from when Pcsx2 recompilers didn't require SSE2
> as a rule).
> 
> (next rev will remove the dead code)

### Revision 1011

> Emitter: Fixed a small bug in the ModSib emitter logic which caused some forms
> of ESP to encode incorrectly.  Implemented CALL/BSF/BSR [x86], MOVQ, MOVD, and
> MOVSS [mmx/xmm].  Renamed ix86_mmx.cpp and i86_sse.cpp to ix86_legacy_mmx.cpp
> and i8x_legacy_sse.cpp.
> 
> iMMI.cpp: Removed mucho dead pre-SSE2 code. (old code can be grabbed from a
> tagged revision, in case it's useful for future reference).
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> This revision contains a lot of changes, and likely breaks something.  So I'd appreciate some extra testing here if possible.  Please report if you experience any changes in behavior or regressions.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> FF12 was breaks at begin the game frame if the EE cycle rate *2 (1* 1.5* is ok)
> but maybe it is issued by ref :P

### Revision 1012

> backup
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> why no stuff :P
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> I'm looking forward to the day microVU will be move onto a branch and we can start testing it
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> Well, you can test it right now - just ucomment #define PCSX2_MICROVU and #define PCSX2_MICROVU_ in Pcsx2Config.h and compile.
> But there is still not enough ...ehmmm... stuff ;) to get it working.

### Revision 1013

> LilyPad:  More minor fixes to failure detection in raw input initialization
> code.  Gabest already fixed the big one.

### Revision 1014

> LilyPad:  Oops.

### Revision 1015

> Emitter: Implemented MOVAPS/MOVDQA, and renamed some vars/classes.

### Revision 1016

> Quick hack to fix Linux compiling. Delete some old code. Minor tweaks that I
> hadn't gotten around to committing.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Note: the change to bittest.h is just a quick workaround, because nothing appeared to be using that version of Emit currently, and gcc did not like calling a member function of void*, as far as I can tell.
> 
> Still looking for a better fix.
> 
> And I thought I might as well get deleting that huge chunk of Hw.cpp out of the way.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Oh, the workaround is much simpler.  I added a .Id by accident.  Remove that and GCC will not complain.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That explains things a bit, then. I'd seen bitbase.Id in a few other places, so I'd just assumed it was as intended.
> 
> I'll remove it and get rid of the ifdef next time I commit, if it hasn't been done by then. Since I'm not planning on any more commits tonight, you'll probably beat me to it, though...

### Revision 1017

> microVU: fixed various typos
> 

**[wisestud...](https://code.google.com/u/103597336786772701411/)**
> 
> Teeken 5 is Black screen at today's update......
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> Try to get the specific rev that it broke, you should start from r1007 or r1008
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> *Shoots wisestudiodev from a nearby rooftop*

### Revision 1018

> Change some magic numbers to enums and defines and rearrange things a little...

### Revision 1019

> Silly bug made each EE branch count as 0 cycles.
> Enjoy some &quot;free&quot; speedups :p
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> I saw you move a single line, how much this can speedup games? Just interesting
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Most of our major speedups have been 1-3 line changes to EE cycle rates.
> 
> This is the magic of EE cycle rates.  They control the effect Mhz rating of the EE, and less Mhz means less work for the emulator.  In this case, we were losing cycles on the branch instructions, and that caused the emulator to run a lot of instructions at &quot;no cost&quot; effectively giving the EE a 400mhz clock instead of a 300mhz one (affects mostly games that spin a lot, like INTC_STAT ones and stuff).
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> nice work, from 60 to 73
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> Yes that fixes the speed drop I get on r999 compared to r998/r1012
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> This really a speed up it seems speedhacks returned to speed that was before 999
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> Yea this seem to bring some 8~12% speedup for most games.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Anyway this is regression of X2 hack syncronization
> 

**[rodiablo...](https://code.google.com/u/100226718327213712404/)**
> 
> @Autor@yandex,ru
> Well, you always have 1.5X hack, so no big deal. ;)
> 

**[Luke.Her...](https://code.google.com/u/116620660737528306021/)**
> 
> Thanks, I'm gonna give it a try! :)

### Revision 1020

> Emitter: Fixed a GCC compilation error; Implemented MOVNT/MOVLH/MOVHL/PMOVMSKB,
> and tied in all old emitter references to MOVAPS/MOVDQA to the new versions.

### Revision 1021

> Emitter :Implemented Packed logical operations (PAND/POR/ANDxx/ORxx/etc),
> ADDxx/SUBxx/MULxx/DIVxx, and iRCPPS/iRCPSS.
> 

**[malo.sa...](https://code.google.com/u/114805777212564105655/)**
> 
> hi what is the emitter ? is it used actually ?
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> as you may guess from the comments, this revision breaks charlie and the chocolate factory (just tested it then put the lines back in)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> thinking about it, would be better anding the address from fs with the memory size (well 0x3fff or 0xfff), i know thats basically what hes doing in the original code, but not quite as accurately :P
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I didn't mean to commit that either.  I deleted the code to test and forgot I deleted it. :/
> 
> Also, I'm still quite sure that code is just masking some other error in the VUs, by effectively clearing &quot;garbage&quot; out of the upper bits that shouldn't be there anyway.  But then I'm not going to spend time trying to fix it properly when there's a newer vurec on the horizon. :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> ... for that matter, did/can you test using AND instead of CWDE?  If Charlie works, I'd say go with that instead.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> ok now its fixed, ill get rid of the negative :p

### Revision 1022

> The things Visual C++ lets you get away with...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Heh yeah that's because msvc doesn't parse templates unless they're actually referenced.  So there's a lot of unreferenced code int he new emitter and VC won't bother to generate errors until something actually makes use of it.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Trouble with that is that by the time you go and use it, and find out that there are errors in it, you may have forgotten why the code was written like that initially, so it's harder to fix...
> 
> Of course, if it really becomes a problem, you could always put the unreferenced code behind ifdefs. Gcc won't touch it then.
> 
> Of course, that's why Cache.cpp broke without anyone noticing. (It could probably be fixed. It just uses memLUTR and memLUTW all over the place.)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> My beef with the pre-parsing that GCC does (which is defined by the standard -_-) is that it's inherently incompatible with the way C++'s parser works in all other language cases -- namely that it's a single pass parser which is *not* meant to have code implementations mixed with the type definitions.  When you mandate template ahead-of-time parsing, and then use templates that call other templates, you end up entering a world of pain where you have to fight like hell to make sure inter-dependent code from either template is available to both.
> 
> But otherwise, yeah, finding syntax errors is fine.  I wouldn't mind if msvc did that too.  I just don't want it to resolve function/variable names until I create instances of the template later on, once all my vars have been safely defined.  In fact, that would (if it were standard!) been a great boon to improving and simplifying C++ header hell. (cries)

### Revision 1023

> microVU:
> -implemented the ability to run VU's for x amount of cycles, instead of running
> till the microprogram is completed (some games can get stuck in infinite loops,
> so this is needed)
> -fixed some errors...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Some games apparently &quot;spin&quot; the VU0 in the background indefinitely, and then expect to stop it and put it to use when needed.  But afaik, the VU1 should never be used in such a way.

### Revision 1024

> Put a different fix for bad J/JALR jumps (Charlie and the Chocolate Factory)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> This also fixes the crashes on Guitar Hero 3 and Tony Hawks games when the recompilers are enabled

### Revision 1025

> LilyPad:  Fixed a potential threading issue when read input in gs thread is
> disabled.  Odds of the issue being a problem, while perhaps significantly
> greater than 1/&lt;number of atoms in the universe&gt;, weren't too high.

### Revision 1026

> Bugfix for the new emitter: ([xmm/m128],xmm) form of MOVQ was generating the
> wrong opcode (introduced in r1011).  [other changes are a work in progress for
> more instruction additions]

### Revision 1027

> Fixed Tekken 5 regression causing black screens and missing text

### Revision 1028

> Resolved  Issue 168  with FFXII crashing with DMA error due to cancelling a
> scratchpad transfer before it happened, how silly of me :p
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yay I can test the emitter instructions on FFXII again! :D

### Revision 1029

> More work on cycles. FPU is slower than assumed earlier.
> Also added COP0 DIE bit handling, that disables the EE's dual issue
> capabilities.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yeah DIE is supposed to be for debugging purposes only and, perhaps, for some special kernel level thread-safety or IRQ-safety code.

### Revision 1030

> Emitter: Changed a lot of 'i's into 'x's, because...
> 
> &lt;JakeStine&gt;sudonim says he likes xMOV better than iMOV as an emitter prefix. I'm
> wondering if I should go ahead and change it.
> &lt;JakeStine&gt;I tend to favor logic, but everyone else just thinks it looks like
> iMac and iPod
> &lt;JakeStine&gt;I just don't want to have to change it more than once.
> &lt;cotton&gt;well 'x' is like the algebraic variable, which can be anything
> &lt;cotton&gt;so it does kindoff make sense
> &lt;cotton&gt;cuz like
> &lt;cotton&gt;you have xSOMETHING, where SOMETHING is all the different emitter
> functions
> 
> ... I'm sold. :p
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> lol
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> I hope that you will not change it to another prefix, like lolMov :P
> 

**[mattme...](https://code.google.com/u/117839144608630514516/)**
> 
> stuffMOV is the obvious choice.
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> iMov ... does sound like an apple product XD
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> i think plz would be a better prefix, much more polite.
> 
> Like:
> 
> plzMOV
> plzADD
> 
> and to clear regs you could have
> 
> tyvmClearXMMRegs  :p
> 

**[DantePi...](https://code.google.com/u/118230273453543648993/)**
> 
> I know what not your fault, but has decided to write to the knowing person... Can create issue for kingdom hearts some pictures hang up on last (or even all audits), nevertheless on the official version all works (the first time hangs up in the end of a picture with the storm beginning on the island, the second time after a meeting with the first boss... It is possible as further, and hangs up not in skript to the scene and in looked through dialogue)
> PS I apologise for my bad English
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Well, if it's a prefix for an emitter, I'd think the logical choice would be another prefix that been used at Apple, e. (eMOV, eADD, eRegister, etc...)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And, at a note, Linux still compiles. Bitches a little about iJccKnownTarget on line 73 of jmpcall.h a dozen times, but everything is still working. Which is good, because I got home late, and don't have time to work on pcsx2 at all tonight...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Ok, I think I can fix that with a (uptr) typecase addition.
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> Tekken Tag works fine now, no more black screens.. but is much slower, especially on the snow stage and in the temple stage.

### Revision 1031

> Emitter: Implemented SQRT/RSQRT/UCOM and all variations of SSE CVTs (omg those
> were a nightmare)  [also patched old emitter to use new MOVD implementations --
> missed those earlier].
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Ah, forgot I also did SSE's MIN/MAX implementations in this update as well.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> BTW, Jake i see you improve emmiter for a much revisions, but what it gives, just don't know what emmiter in PS2
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> emmiter isnt in the PS2 thats why :p the emitter is part of the eerec and vurec's
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> The emitter is what generates x86 code.  Diagrammed:
> 
> Mips Machine code -&gt; Pcsx2 Recompiler -&gt; Emitter -&gt; Recompiled x86 Machine Code -&gt; Execution (yay!)
> 
> The current emitter had roughly 15-20% coverage of available x86 instructions and forms (registers and parameters allowed to be passed to those instructions).  It also had bugged support of some of that which it did support, in that using certain forms of indirect addressing (ie, [esi+0x30]) would potentially generate bad code.  And it was completely non-typesafe, as you could accidentally pass an x86 register into an SSE function, for example (and it would have thus generated bad code).
> 
> All these things are fixed with the new emitter.
> 

**[malo.sa...](https://code.google.com/u/114805777212564105655/)**
> 
> is pcsx2 able (I think at the recompiler level) to find some advanced Mips code pattern like IF, WHILE , CASE.....
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Not currently.  We've worked on a dead loop detection system off and on with moderate success but it's not svn-ready yet, and only gives a noticeable speed boost on certain games.  [IF/CASE aren't optimizable so much -- remember the MIPS compiler has already optimized them, so what we're doing is recompiling optimized code in most cases].
> 
> Still, some games have dumb (or complex) idle loops that spin on various data or hardware registers (or nothing at all), and detecting/optimizing those would be an improving.
> 
> Generally speaking we'll find a lot more speed in other areas of the emu, without introducing potential incompatibilities.  And Speedhacks can, to some extent, act as reliable WHILE() skippers.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> ... and speedhacks are usually just a couple lines of code, where as detecting while loops correctly is somewhat more complicated, so that's why we tend to favor speedhacks -- they're easy ;)
> 

**[malo.sa...](https://code.google.com/u/114805777212564105655/)**
> 
> thanks for the clarification
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> For a full 100% coverage of all x86 instructions (I know something like that would be an immense undertaking in itself) would we require current level pc`s, or are they something that all pc`s support?
> 
> Mind the noob question but I find all this stuff really fascinating.
> 
> And secondly, is the covering of more x86 instructions the overall key to future speed increases / greater compatibility with pcs?
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> It could be beneficial to speed yes.  One of the reasons I started the emitter is because I wanted to do some basic optimizations and couldn't because the indirect (memory operand) forms of the SSE instructions I wanted to use did't exist in the emitter.  And when I realized that basically *none* of the SSE instructions supported this form in our current emitter, it seemed logical to remedy the situation.
> 
> But as important really is the type safety and parameter checking.  It speeds up development time and reduces the likeliness of bugs (for example, some of the old SPS problems of the VUs prior to Playground were due to errors in register selection that a smarter emitter would have disallowed).
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> Hmmm. So it seems to be just like MicroUV in terms of importance and compatibility. But it works right now!
> MORE!!! :)

### Revision 1032

> Emitter: Yay!  More instructions!  All forms of PADD/PSUB/PSRL/PSLL.  I'm
> getting closer!

### Revision 1033

> microVU: added support for logging complete micro programs saved to the files
> microVU0.txt/microVU1.txt (in the logs folder)
> 
> note: currently the code only lists the opcodes without the operands.

### Revision 1034

> LilyPad, Sio.cpp both modified to never allow pads in first slot on either port
> to be unplugged, as it broke things.  Unplugging pads from other slots seems to
> work fine, when using multitap (When not, obviously no such pads in the first
> place).

### Revision 1035

> Added PMIN/PMAX/PMUL/PCMP/PSHUF/PUNPCK/UNPCK/PACK instructions to the new
> emitter [this basically finishes all MMX instructions -- just some SSE2/SSE3 and
> SSE4 mess left!]
> 

**[andreabo...](https://code.google.com/u/104155387423468329075/)**
> 
> with this coding speed next release will be 1.0 or 1.1 directly :)
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> This coding brings speed or compatibility or safety?
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> See earlier revision posts, he spoke about it in long detail

### Revision 1036

> Fixed a small bug from my last commit (mostly only affected debug builds), and
> implemented PALIGNR/MOVSLDUP/PABS/PSIGN/PEXTR/PINS.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Here we go again...
> 
> Main errors I'm having issues with:
> implement/xmm/arithmetic.h:28: error: declaration of 'unsigned char Modcode'
> implement/xmm/arithmetic.h:24: error:  shadows template parm 'unsigned char Modcode'
> implement/xmm/arithmetic.h:75: warning: ISO C++ forbids declaration of 'ShiftHelper' with no type
> implement/xmm/arithmetic.h:75: error: expected ';' before '&lt;' token
> 
> So the main issues there are the nested use of Modcode, and it not liking the declaration of Shifthelper in SimdImpl_Shift.
> 
> There are a bunch of errors in shufflepack.h where imm should be imm8 (which is easy enough to fix), but lines 259 and 265 also shouldn't be using 'to'. Presumably, they'd use dest, but I ran into issues with that as well...
> 

**[VNL...](https://code.google.com/u/108842842380819383560/)**
> 
> const Woot&lt;0x00&gt; PS
> w00t?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Ah, well, with any good emitter, you have to have planty of woot on hand to make it work... :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> ok, Working on it.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Alright think everything should be fixed.  Committing in a minute.
> (And if you haven't noticed already, 2-3 small errors in templates will spit out like 75-100 errors per file, heh).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I've definitely noticed that one compiler warning gets magnified into hundreds. And yeah, it keeps trying to process after an error, and tends to generate a dozen more...

### Revision 1037

> Linux: Fix some GCC compilation errors.  And update the msvc project (somehow
> didn't get committed last night, but only change header files so prolly didn't
> break anything).
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I think this should fix both of the Shifthelper errors.  The second one was likely because the first one was failing t declare the type properly, so subsequent attempts to use the type generated errors like the type didn't exist.
> 
> (but damn, I wish GCC would just say &quot;Type not declared or not declared properly&quot; instead of cryptic damn ISO C++ errors/warnings).
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> Cannot compile it with ICC:
> nontype &quot;x86Emitter::Internal::SimdImpl_ShiftWithoutQ&lt;OpcodeBase1, Modcode&gt;::ShiftHelper [with OpcodeBase1=OpcodeBase1, Modcode=Modcode]&quot; is not a template	H:\SVN\PCSX2\PCSX2\pcsx2\x86\ix86/implement/xmm/arithmetic.h	75
> 

**[malo.sa...](https://code.google.com/u/114805777212564105655/)**
> 
> ICC is the intel compiler ? If yes , ever when it compile it crashs a lot during execution.. at least for me with the 11.0 evaluation version
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> 72  class SimdImpl_Shift : public SimdImpl_ShiftWithoutQ&lt;OpcodeBase1, Modcode&gt;
> 
> should probably be changed to
> 
> 72  class SimdImpl_Shift : public SimdImpl_ShiftWithoutQ&lt;OpcodeBase1&gt;
> 
> as well then
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Nah, I only removed the Modcode from the Shifthelper child class.  ICC is known to have inabilities at compiling templates.  I'm not going to worry with errors from ICC unless GCC also has an issue with it.
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> to malo.sasha:
> Intel Compiler, of course, v11.0.066.
> But previous versions fully compilable AND playable. Latest version I compiled and tested is 1035. Here is the exe:
> http://rapidshare.com/files/224037161/pcsx2_ICC.7z
> 

**[malo.sa...](https://code.google.com/u/114805777212564105655/)**
> 
> ho , so maybe i lacked some luck when i tried ; btw do you see any speed up with it
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> Yes, there is some speedup. Different for various games.
> For example, Virtua Fighter 4 Evo:
> MSVS2008 - max 37 fps, average 35
> ICC - max 42 fps, average 41.
> 
> But for Warriors Orochi 2 (fullspeed):
> MSVS2008 - average 87% CPU load
> ICC - average 80% CPU load
> Not so impressive, as for VF4.
> 
> Anyway, there IS reason to make PCSX2 compilable with ICC, as you can see...
> 
> Oh, BTW. Forgot to mention... This exe compiled for Core2 ONLY (needs SSSE3). Just because I have Core2 e6550. :)
> 

**[Ragha...](https://code.google.com/u/103511942133025479294/)**
> 
> Isn't PCSX2 quite incompatible with SSE2?
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Are you sure  that it's fix linux build? For it it's not true:
> 
> gcc -DPACKAGE_NAME=\&quot;pcsx2\&quot; -DPACKAGE_TARNAME=\&quot;pcsx2\&quot; -DPACKAGE_VERSION=\&quot;0.9.6\&quot; -DPACKAGE_STRING=\&quot;pcsx2\ 0.9.6\&quot; -DPACKAGE_BUGREPORT=\&quot;zerofrog@gmail.com\&quot; -DPACKAGE=\&quot;pcsx2\&quot; -DVERSION=\&quot;0.9.6\&quot; -DSVN_REV=\&quot;Revision:\ 1037\&quot; -DNDEBUG=1 -DPCSX2_FORCESSE3=1 -DPCSX2_FORCESSE4=1 -DSTDC_HEADERS=1 -DHAVE_SYS_TYPES_H=1 -DHAVE_SYS_STAT_H=1 -DHAVE_STDLIB_H=1 -DHAVE_STRING_H=1 -DHAVE_MEMORY_H=1 -DHAVE_STRINGS_H=1 -DHAVE_INTTYPES_H=1 -DHAVE_STDINT_H=1 -DHAVE_UNISTD_H=1 -DENABLE_NLS=1 -I. -I./.. -I./../../   -I./../../../common/include -I./../../../3rdparty -I/implement  -I/implement/xmm    -pipe -msse -msse2 -O2 -Wno-format -Wno-unused-parameter -Wno-unused-value -Wunused-variable  -fno-guess-branch-probability -fno-dse -fno-tree-dse  -fpermissive -Xlinker -zmuldefs  -MT ix86.o -MD -MP -MF .deps/ix86.Tpo -c -o ix86.o ix86.cpp
> In file included from ix86_types.h:702,
> from ix86_internal.h:21,
> from ix86.cpp:37:
> implement/xmm/arithmetic.h:75: warning: ISO C++ forbids declaration of ‘ShiftHelper’ with no type
> implement/xmm/arithmetic.h:75: error: expected ‘;’ before ‘&lt;’ token
> In file included from ix86_types.h:704,
> from ix86_internal.h:21,
> from ix86.cpp:37:
> implement/xmm/shufflepack.h: In member function ‘void x86Emitter::Internal::SimdImpl_PInsert::ByteDwordForms&lt;Opcode&gt;::operator()(const x86Emitter::xRegisterSSE&amp;, const x86Emitter::xRegister32&amp;, u8) const’:
> implement/xmm/shufflepack.h:186: error: ‘imm’ was not declared in this scope
> implement/xmm/shufflepack.h: In member function ‘void x86Emitter::Internal::SimdImpl_PInsert::ByteDwordForms&lt;Opcode&gt;::operator()(const x86Emitter::xRegisterSSE&amp;, const void*, u8) const’:
> implement/xmm/shufflepack.h:192: error: ‘imm’ was not declared in this scope
> implement/xmm/shufflepack.h: In member function ‘void x86Emitter::Internal::SimdImpl_PInsert::ByteDwordForms&lt;Opcode&gt;::operator()(const x86Emitter::xRegisterSSE&amp;, const x86Emitter::ModSibBase&amp;, u8) const’:
> implement/xmm/shufflepack.h:198: error: ‘imm’ was not declared in this scope
> implement/xmm/shufflepack.h: In member function ‘void x86Emitter::Internal::SimdImpl_PExtract::ByteDwordForms&lt;Opcode&gt;::operator()(void*, const x86Emitter::xRegisterSSE&amp;, u8) const’:
> implement/xmm/shufflepack.h:259: error: ‘to’ was not declared in this scope
> implement/xmm/shufflepack.h: In member function ‘void x86Emitter::Internal::SimdImpl_PExtract::ByteDwordForms&lt;Opcode&gt;::operator()(const x86Emitter::ModSibBase&amp;, const x86Emitter::xRegisterSSE&amp;, u8) const’:
> implement/xmm/shufflepack.h:265: error: ‘to’ was not declared in this scope
> In file included from ix86_types.h:713,
> from ix86_internal.h:21,
> from ix86.cpp:37:
> implement/jmpcall.h: In member function ‘void x86Emitter::Internal::JmpCallImplAll&lt;isJmp&gt;::operator()(const T*) const’:
> implement/jmpcall.h:73: warning: there are no arguments to ‘iJccKnownTarget’ that depend on a template parameter, so a declaration of ‘iJccKnownTarget’ must be available
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Keep in mind Jake doesn't have a way of testing it. In this case there were several different issues generating the errors. One of them's been taken care of. The ones remaining were:
> 
> 1) It doesn't like line 75 of arithmatic.h. I'm assuming it's not inheriting something correctly. That's the main one I was having problems with.
> 
> 2) 3 imm's in shufflepack.h were missed. (And why do I keep wanting to type 'shufflepuck.h'?)
> 
> 3) Lines 259 and 265 look like they were copied and pasted without adjusting the variables to account for different parameter names. Trouble is, if I substitute 'dest' for 'to', then it doesn't like the variable types...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Me: &quot;Fix some GCC compilation errors.&quot;
> 
> Zey: &quot;Are you sure  that it's fix linux build? For it it's not true:&quot;
> 
> I used the word &quot;some&quot;, not &quot;all.&quot;  I did so intentionally, because I am in fact really smart.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> No argument here. :)

### Revision 1038

> Added PMADD/HADD/INSERT/EXTRACT instructions, and fixed more cross-compiler
> problems.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That wiped out the original errors. Now, to deal with the errors it never got to because it halted on the original ones... :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Which I'm taking care of right now. Just a few function parameters that should have been const...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And that's committed...
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> Hi, Jake
> I test some games, all games's graphic has big errors, primary the light
> process, for example, the fatal frame is almost daylight. and the DQ8 seems
> has HDR effect......
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> @Jake.
> This commit is the one giving me wierd/corrupt graphic in some games.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Ah, doh.  Found the problem.  I inverted some instances of &quot;from&quot; and &quot;to&quot;.  My next commit (in a while) should fix it I hope.  Thanks.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Causes texture lightning bug in GoW Kratos and all characters are white
> 

**[ItsAGraf...](https://code.google.com/u/112764252814538309434/)**
> 
> ICC is OK now!

### Revision 1039

> Linux: Fix the last of the GCC compilation errors.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Got to love the error message this fixed:
> ix86_legacy_sse.cpp: In function 'void SSE_MOVMSKPS_XMM_to_R32(x86IntRegType, x86SSERegType)':
> ix86_legacy_sse.cpp:271: error: invalid initialization of non-const reference of type 'x86Emitter::xRegisterSSE&amp;' from a temporary of type 'x86Emitter::xRegisterSSE'
> 
> I figured it out, but plain english by gcc would have been nice... :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> And, as is obvious now, msvc compiles it fine. :p
> 
> That was btw the first ever msvc/gcc C++ error I had to resolve, a couple yrs ago on another project -- and it is again another totally asinine imposition by the ISO C++ Standard Committee that has absolutely no sane purpose, except that they arbitrarily decided that having non-const temporaries would be potentially confusing or lead to unintended consequences in the most obscure of situations.  Yet they still allow this, even though the compiler is fully capable of resolving it as being retarded:
> 
> int&amp; ReturnJunk()
> {
> int i=5;
> return i;   // lets return a reference to a stack variable.  That's safe!!
> }
> 
> (the standard has a justification for why this is still allowed, but my brain, in an attempt to maintain its own health and sanity, culled it from my memory banks)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> For the record, those particular cases should have been const anyway, since the called function performs no modifications.  But there are other cases where having non-const temporaries could be very handy:
> 
> MyJpeg = LoadJpeg( CreateBinaryStream( SrcFile ) );  // fails because a BinaryStream object is inherently non-const, since it has to maintain read pointers and junk.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, I kind of wish that there was a non-standards compliant fork of gcc. Or that a lot of the more pedantic, we're-breaking-this-to-comply-with-standards stuff would be disabled when you use -fpermissive. (Which we have to have on to get this to compile anyways...)
> 
> This is improving my C++ skills, at least. I have a tendency to treat C++ like C, so I end up not being sure of the ins and outs of a lot of the more advanced features.
> 
> The way C++ is set up really makes me wish for the flexability and simplicity of Ruby, too. (Not the speed, though...)

### Revision 1040

> Protect manual pages again after running code in them for a while, should speed
> up some games and probably not significantly slow down any.
> Related new speed hack, fast-forward a block starting at 0x81FC0 which some
> games (FFX) run a lot.  This block is also excluded from the previous feature.
> Rearrange configuration file and speed hack dialog.
> 

**[sudonim1](https://code.google.com/u/sudonim1/)**
> 
> Also: break linux compilation, but that's standard.
> 

**[sudonim1](https://code.google.com/u/sudonim1/)**
> 
> Er, and first change was primarily to fix persistent slowness when booting games from the BIOS.  Forgetting things in commit messages is another good reason not to make multi-feature commits.
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> Impressive Job.
> Just 1 note. I got some bad/corrupt graphic in god of war 2 and Bleach blade battlerss 2 and possibly other games. I cant really confirm if this is the problematic commit. THe last working one I've compiled is 1030. And from the look of the  others commit, this one is probably the one causing it.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> The Linux break will be easy enough to take care of, though. It's just that the changes to windows/HacksDlg.cpp &amp; WinSysExec.cpp need to be made to Linux/HacksDlg.cpp &amp; LnxSysExec.cpp as well. And there's a reason why the file names are so similar.
> 
> And, of course, I need to alter the dialog box to add the new hack.
> 
> I'll take care of that pretty soon.
> 
> It's a lot easier to fix then the emitter changes, because templates vary a lot more between platforms.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> @wagnard: I'd like a confirmation on the gfx regression.  Any one of the emitter changes could be causing it, really.  Subtle typos in the SSE instructions can result in graphics errors that are specific to certain games and stuff.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> I see the X3 is gone now
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> X3 is obsolete.  It's main purpose for retention was SotC, which gets *much* better results from the VU Cycle Stealer.
> 

**[Luke.Her...](https://code.google.com/u/116620660737528306021/)**
> 
> Final Fantasy XII's graphics got broken with this speed hacks, a huge golden arrow is showed in the airship destination screen xD.
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> I loose 5-10fps on almost every game because of the missing EEx3 hack
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> the EEx3 hack gives false FPS readings.
> a game can say its running at 60fps, but its really running at ~50fps for example...
> 
> we have too much hacks, so its only natural we start removing the unstable ones.
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> I mainly make tests on the speed(I don't play games)and I can see if the game is running slower/faster without looking at the fps counter.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> a)  Stop benchmarking opening title screens and menus.  kthx.
> 
> b) The X3 speed hack even at its best never gave more than 4fps bonus over X2 in-game (it could really speed up menus tho).  It's techniclly, theoretically, realistically, logically, and absolutely impossible for it to have ever given more than that for any game that, say, actively renders more than 3 images on screen.  And in most of the games that got the max 4fps speedup, the INTC_STAT hack gives much better results anyway, without breaking gfx and stuff.  We only left X3 in for SotC which, incidentally, works a lot better with the new VU Cycle Stealer anyway.
> 
> c) We've done a public service:  Stop using X3, and enjoy games being emulated correctly for once!  yay! :D
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> I'm not talking about menus(Tales of the Abyss for example).The character is moving slight slower without EEx3.And btw the INTC Sync hack makes an infinite loop in KH2 when you're fighting that dragon machine boss(one of the last bosses)
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Ok. About the x3 hacks, there were 3 games that x3 really worked nice for me. (Metal Gear Solid 3 and God of War series) The new speed hack indeed give a speed boost together with 2x cycle but it adds some graphic corruption in Metal Gear Solid 3 when the bar is set in the middle.)
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> Tales of the Abyss hangs with the X3 hack -.-
> funny I didn't compile yesterday cause it was getting late but I saw a new speedhack and thought.... maybe the're finally gonna kick the stupid X3 XDDDDD
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> &gt;&gt; Tales of the Abyss hangs with the X3 hack -.-
> 
> hehe, yea I was thinking the same thing.  It hangs randomly when entering and leaving the world map and battles, iirc.  Also, I'm pretty sure the KH2 INTC_STAT lockup was fixed weeks ago.  I did fix a bug that caused the hack to hang.  Dunno specifically if it resolved the endgame hang on KH2 tho.
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Well it's great for me that i finally get off X3 hack, +1 for commit
> 

**[v...](https://code.google.com/u/101166271595531263498/)**
> 
> Tales of the Abyss hangs but I don't know from what(I've tried disabling and testing with or without any of the hacks,but it hangs/crash with any of the hacks,if I disable all of them then it's ok but if I enable any of them then it hangs)
> 
> And about KH2 and INTC,the state is created with revision that isn't older than r998(I don't remember which rev. exactly I used when I played that game but I'm sure it's not older than r998)
> 

**[Wagnar...](https://code.google.com/u/100034028364404617814/)**
> 
> @Jake
> R1038 is the problem.
> 

**[ny11...](https://code.google.com/u/102796033548098187695/)**
> 
> Hi. This rev is a bit faster.
> 
> On Tekken 4 you can see some insane corruption.I tried changing EE/VU recs around and it can vary from slight to severe corruption. Virtua Fighter 4 is faster. Also for the 1st time the x2 hack works on all my games it used to slow others while boosting most.
> 
> =)

### Revision 1041

> Linux: Fix compilation, and add in the new hack. I may work on making the dialog
> look better in a bit...

### Revision 1042

> Linux: Clean up the hack dialog in Linux.

### Revision 1043

> Linux: Minor fix for the hack dialog box.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> The text wasn't being defaulted properly when you first go in...

### Revision 1044

> Started consolidating the various Dump routines, most of which are broken, into
> one file.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> This way they are in one place, and it's easier to remember that they need to be fixed...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> ...could be fixed :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> It wouldn't be that difficult to fix, really. The main thing is updating the variables, and get it into a nice readable format.
> 
> Not particularly high priority, though.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> O'k. So it was you who broke debug build for the first time. iR3000A.cpp should be taken from r1047.

### Revision 1045

> Fixed a bug from r1038.  PMADD and HADD instructions had inverted to/from
> fields. &gt;_&lt;
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I actually spent 8 hors redoing most of the API, only to find out that the mew approach completely broke MSVC's optimizer and linker.  Pcsx2 took over 3x as long to compile, and generated totally crap code.  But the emitter api was a lot prettier! *cries*
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> *pet pet* don't cry *smile*
> now I can test the new speedhack a little XD
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Yep, fixed
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> Hi,Jake
> the fatal frame can't work with zerospu2 (spu2-x works well), no sound and slower. other games have not this issue.

### Revision 1046

> ZeroGS: Apply Zeydlitz's patch from  Issue 174 .
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> this needs appling to zerogs dx too i think doesnt it?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, it does, doesn't it? I tend to forget about the non-opengl side of ZeroGS...
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> I think Zeydlitz only working on gl part of zerogs...
> Anyway, zerogs is Zerofrog's code, so any changes to it must be made by him right ?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That code should be the same in both, though.
> 
> As far as zerogs goes, while it's zerofrogs code, we had permission to modify it for playground, and all the playground changes to the whole emulator got merged in, including to plugins.
> 
> And to keep it in sync with pcsx2, changes are occassionally neccessary. So right now, it's essentially in maintainance mode. I'll make small changes occassionally, to keep everything working and make minor improvements.
> 
> But I'm not going to do anything radical to it without his permission...

### Revision 1047

> Finished the emitter, complete with code cleanups! :)  (added last few SSE
> instructions, and inserted placebos for some future additions to the x86
> portion, regarding xchg/xadd/etc).
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> Inserted placebos... :&quot;) What does that mean?
> 

**[trigunflame](https://code.google.com/u/trigunflame/)**
> 
> These revision comments aren't for stupid questions. How many times have various people said that? Look up placebo - it's fairly obvious what he means by it.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> There were a few minor compilation breaks in gcc on this one, all in moremovs.h. The functions in question seemed to be ones that weren't used yet, so I just ifdeffed them for the moment, with comments as to why gcc didn't like them...
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> Thanx, arcum42

### Revision 1048

> Apply r1046 to ZeroGS DX as well. Ifdef a few things from r1047 so Linux
> compiles. A few minor changes.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> And there dubug build is brocken too. moremovs.h have additional issue with OpcodeA etc (line 83 and 95).

### Revision 1049

> Readjusted my Gifsplit nonsense to refix Gradius V videos again, its more the
> value i originally wanted it now anyway :P Fixed  Issue 176
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> the change in IPU.cpp breaks Star Ocean 3's intro video again.
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> yehi know, reopening issue, gonna get someone to revert the ipu change, im quite stupidly mad.
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> 64? But Gif packets aligned by 128 and it's impossible to get a intersections? Or, maybe you want to adjust something else by such little package?
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> thats 128 bits, not quadwords. im just splitting the transfer by a max of 64 quadwords per run. some games (like gradius) start overwriting data as they expect it to have already been transfered, so i cant leave it to the end, but some games check DMA's in strange ways, so i cant just suddenly put all the address pointers and qwc count as if its finished

### Revision 1050

> Reverted the last GIF/IPU change, as per request.
> Timing this stuff is evil :/
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> @&quot;$£~&quot;£ just the IPU change! the other was fine!
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Blame Krakatos :p

### Revision 1051

> Nothing happened here.

### Revision 1052

> So.. I got an &quot;unlazy&quot; day, and coded a bit more of my iop dma handler.
> 
> It's disabled in the code, so that it wont' affect normal users.
> 
> The code isn't working properly yet. Only handlers for cdvd and spu2 are in it:
> - the cdvd one doesn't work because of the way pcsx2 handles cdvd currently
> - the spu2 one seems to work, but it's not implemented in the plugin interface,
> so ATM it's just &quot;faking&quot; it using the old functions.
> 
> So really nothing worth testing, just commiting to let people know I'm actually
> working on it... with long pauses in between. xD
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I suppose I should remove the comment I put in by this code asking if it's still being worked on, then... :)
> 

**[gigaherz](https://code.google.com/u/gigaherz/)**
> 
> don't worry it's gone ;)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Ah, good.
> 
> We just have had a lot of dead code in pcsx2, and I'd been trying to establish which dead code should be fixed, like cache.cpp, which is in for reference material, like the virtual memory code, and which code could just be removed.
> 
> And with the new dma code, I just wasn't sure how long ago it was started, and if it still was underway...
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> cache is a slightly different reason, its our only implementation of the cache, unlike VM where there was already 2 versions of memory management, as its in a seperate file it could probably be left in the repository but unreferenced in the files so it can be removed from the project, at least for now.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, I was planning to leave that in. Things like iPsxMem.cpp, I'd love to take out, but I'm letting Jake take care of it once he thinks we won't need to refer to the VM code.
> 
> Come to think of it, we don't need any of those *.asm files any more, do we? Linux uses the *.S files, and Windows just inlines the assmbly. I think those were from the Windows 64 days...

### Revision 1053

> Moved a few things around. Redid some of the work I did earlier on Hw with the
> non-obsolete version of the code. Changed some code not to use defines...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Interesting to note that a large portion of the slowdown when disabling the recompilers comes when you disable the shift and branch recompilers...
> 

**[teamsystemsltd](https://code.google.com/u/teamsystemsltd@googlemail.com/)**
> 
> thats because whenever you branch from the rec, if it branches in interpreter mode it runs the interpreted opcode following it, presumably until the branch test.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Makes sense. I'll have to think about that a bit...

### Revision 1054

> Ok, I lied -- more work on the emitter.  I forgot to fix up the Jump/Call api
> yesterday and, along the way, did lots of major cleanups. :)
> 
> (and broke linux, probably!)

### Revision 1055

> Save linux from the dastardly deeds of my previous commit, and fix one last
> remnant 'i' from the apple-like naming schemes of yesterweek.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yes, I have a working gcc compiler now!  unfortunately I can't yet figure out how to make patch work rightly.  For really simple patches it was ok, but for the patch of the prev commit it just generated lots of HUNK errors (but no babes *cries*)
> 
> So after an hour I gave up and used svn. :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Nice to hear. Though things break between major versions of gcc occassionally, and I know there was a decent amount of breakage between the version I'm on, 4.3, and earlier versions, so depending on your version, I may still have a bit of patching to do.
> 
> That's cool, though...
> 
> And, yeah, patch is a pain. Usually use a commandline like:
> patch -Np1 -i foo.patch
> 
> to get it to work. Svn's easier, though. 'svn up' to update, 'svn diff' to see differences, and 'svn ci --message &quot;message&quot;' get me through 90% of my commits.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Indeed, the 4.2.4 gcc can't even compile pcsx2 because the -fno-dse option doesn't exist yet.  I had to remove it to test, since I can't get my portable_ubuntu to compile most things, and I didn't know if/how I could use apt-get to download a pre-built one.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Ah. Must have slipped into assuming 4.3 again. I'll have to put in some logic for that one of these days. I think it wasn't neccessary to turn off that optimization in previous versions, though.
> 
> That switch is actually in there specifically to take out an optimization that was causing crashes, as I recall.
> 
> Trouble is 4.3 is a little more uptight occassionally then previous versions, though it is generally better, as well.
> 
> Oh, and it did actually give me an error in iR5900-32.cpp, oddly. It doesn't like:
> xJC( dyna_block_reset );
> 
> on line 1647. Which I can understand, as I don't see a xJC function anywhere...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> It should be defined on Ln 227 of ix86_instructions.h.  But it's a template (and admittedly I'm not sure if it has to be, I'm looking into that now), so maybe the template compilation is causing problems on gcc.
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> -&gt;Indeed, the 4.2.4 gcc can't even compile pcsx2 because the -fno-dse option doesn't exist yet.  I had to remove it to test, since I can't get my portable_ubuntu to compile most things, and I didn't know if/how I could use apt-get to download a pre-built one.
> 
> Just use sudo apt-get install gcc build-essential :). You will have almost everythings for compile :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Ah, I see it now. My eyes just skimmed over it in the search results.
> 
> Error I'm getting is:
> ix86-32/iR5900-32.cpp:1648: error: no matching function for call to 'xJC(void (&amp;)(u32, u32))'
> 
> And combined with the fact that there was a function named Xcc, that led me to the wrong conclusion... :(
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Or maybe it's just being fussy. Changed it to:
> xJC((void *)dyna_block_reset );
> 
> And it seems to be compiling. Lord knows I've had issues with callbacks, void *, and gcc before.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Gah.  Gcc makes everything so hard.  I know that the problem is but it's going to take some fenegalling to fix.  I thought the template would be enough, but it's not. &gt;_&lt;
> 
> (worst part is I might have to make type unsafe code to circumvent this C++ standard 'feature' ... )
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, I remember the fits the Linux plugin callbacks gave me when we converted to C++, for similar reasons.
> 
> At least it compiles with that typecast. And I noticed you resolved some compiler warnings that had plaguing the emitter for a while...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Ugh, I can't make it so the (void*) isn't required.  How lame.  Also, on some other things I had to do a paired (void*)(uptr) to get gcc to produce warning free code.  Hmm, maybe I'll just make a macro (yuck)... but that'd be more readable than alternatives.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Also, I like this when I compile:
> 
> -DPACKAGE_BUGREPORT=\&quot;zerofrog@gmail.com\&quot;  :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Got it. Change XC to:
> template&lt; typename T &gt; __forceinline void xJC(T* func )		{ xJcc( Jcc_Carry, (void*)(uptr)func ); }
> 
> The const was the problem.
> 
> And, yeah, it still has zerofrog's e-mail on it. I never quite felt like putting my e-mail there, and wasn't sure what e-mail to put, so I just left it alone...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Make that &quot;change xJC', sorry.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> removing const fixes it?  That makes NO sense :/
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yep. Makes very little sense, and if that's what was causing the error, it's silly, but if it works...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yeah.. hopefully won't cause problems later on.  I'm not a big fan of leaving off const when it should be implied, since it means later on I could end up being forced to leave const off other pointer vars too, if I end up using them on these functions.
> 
> But yeah I seem to vaguely recall reading some inane justification on why functions aren't allowed to have const qualifiers on their pointer type (can't remember if it was a c++ standard doc or a gcc doc tho).  It was non-sensical and not based on any reality of programming as we know it (as usual).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> It's a shame, but that's C++. It seems like it's designed to hinder the programmer more then help them.
> 
> Unfortunately, I always find myself wishing for language features from other languages because of it. Wouldn't have minded Ruby's ability to pass code blocks to functions without really thinking about it here...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Yeah Java and C# can do the same basic thing.  Oh well.

### Revision 1056

> Remove some consts to appease the gcc 4.3.x gods.

### Revision 1057

> Linux: A more complete rendition of the GCC compilation fix.  Note: GCC requires
> non-const qualifiers on function pointers and function pointer-templated
> parameters, but not on void* (didn't know they were that different, did you?).
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I also added some EOLs on some files to get rid of GCC's warning about there not being an EOL at the end of a file.  (that's a GCC-specific thing due to the fact that such files are malformed an unreadable on like HP-UX or some other obscure mainframe unix)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Probably a good idea. And the warnings are somewhat at a minimum when compiling standardly, btw. If you switch to a debug build, I've set it to show more of the warnings there. (And there were a lot more then there are now when I started; I've gone through and eliminated a bunch of them several times.)
> 
> And if you really want to see a nightmare, try taking out the -fpermissive flag sometime. You will *not* be able to compile...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Alright, I'll fiddle with it.
> 
> MSVC can have a lot of warnings too, but we usually set the warning level to 3.  Change the warning level and it spits out a million crazy warnings too, but of course, 99% of them are junk.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Basically, the ones showing at debug level are what used to show all the time. One nice thing is that I was able to tell it not to show a number of the more useless ones.
> 
> Now the errors you get when you take -fpermissive off are all from code that gcc did not have an issue with then it was in a C file. It's basically code that they *think* you shouldn't be doing in C++, but they'll let you get away with if you define that flag.
> 
> Oh, and if you see warnings about unused variables, make absolutely sure they're unused before getting rid of them. There are some variables that come up that way because they are only used in Windows or Devbuilds, or such. I've ran across that one before...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Well I failed at getting GCC 4.4.0 to compile.  Gave me some stupid error &quot;cannot compute suffix of object&quot; which appears to indicate some missing dependency, but isn't clear on telling me which. &gt;_&lt;
> 
> But 4.2.3 seems ok except I'll have to go and remove all those command line options for a dozen files or something, to compile more than the couple subfolders I have set now.  Just.. more.. busywork. :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I haven't even tried 4.4.0 myself. It only came out 3 days ago, after all. I've been using the previous version, 4.3.3.
> 
> And I would have thought getting it to compile would just be a matter of modifying configure.ac, just commenting out the line right after the one that talks about gcc 4.3.3...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Looking, I may have to try out Gcc 4.4.0. From the changelog:
> 
> Some of the errors issued by the C++ front end that could be downgraded to warnings in previous releases by using -fpermissive are now warnings by default. They can be converted into errors by using -pedantic-errors.
> 
> I'll have to see if -fpermissive is still neccessary on it...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I wish I could figure a way to make it compile.  I just have no idea what the missing dependency could be... and it has sooooo many. :/
> 
> (it gets about 5 mins into compilation before failing .. the fail happens during configuration of libgcc)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Don't know; apt-get should have gotten any dependencies for you. It's not in the gentoo repositories yet, so I'm checking to see what overlays I have to get it from...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Don't know if this will help, but in the prelease version on Gentoo, this is what they had listed for dependencies, but it was parsed from an e-build, so it's not the easiest to follow. I believe everything in parenthesis is only needed if certain options are enabled. And the package names may be slightly different on Ubuntu.
> 
> &gt;=sys-libs/zlib-1.1.4 || ( &gt;=sys-devel/gcc-config-1.3.12-r4 )
> virtual/libiconv
> &gt;=dev-libs/gmp-4.2.2
> &gt;=dev-libs/mpfr-2.3.0 !build? ( gcj? ( gtk? ( x11-libs/libXt x11-libs/libX11 x11-libs/libXtst x11-proto/xproto x11-proto/xextproto &gt;=x11-libs/gtk+-2.2 x11-libs/pango ) &gt;=media-libs/libart_lgpl-2.1 ) &gt;=sys-libs/ncurses-5.2-r2 nls? ( sys-devel/gettext ) )
> test? ( &gt;=dev-util/dejagnu-1.4.4 &gt;=sys-devel/autogen-5.5.4 )
> &gt;=sys-apps/texinfo-4.8
> =sys-devel/automake-1.9*
> &gt;=sys-devel/bison-1.28
> &gt;=sys-devel/flex-2.5.4
> &gt;=sys-devel/binutils-2.18
> elibc_glibc? ( &gt;=sys-libs/glibc-2.7-r2 )
> sys-devel/gnuconfig
> &gt;=sys-apps/sed-4
> dev-util/subversion
> net-misc/rsync
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> yea well I don't know how to make any of that junk work anymore.  Apt-get just tells me nothing is found if I use anything other than major package names (ie I can't specify versions, so getting odd-number devel versions of stuff isn't really possible).
> 
> Back in the old days I honestly had an easier time with linux, when everything just required I download the source, ./configure, and make/make install.  But dependency chains have grown so complicated that it's unrealistic anymore to do that. -_-
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I'm not that great at apt-get myself, partially because I've gotten fairly used to the way Gentoo does it, which is a bit different. And 4.4.0 only came out a few days ago, so there isn't much online.
> 
> But I've tried Linux from Scratch, so I've done the whole download, configure, and make, make install thing.
> 
> I know you said Ubuntu, but I believe you said it was some portable edition. Are you using wubi or what version are you using?
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> http://portableubuntu.demonccc.cloudius.com.ar/
> 
> Runs via CoLinux. :)
> I'm not expecting to really be able to run pcsx2, but it allows me to run GCC in a true linux environment and get all the warnings and errors first hand.  Assuming I can get it to the point where it's happy enough to compile crap.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Cool. I'll take a look at it from Windows and see what I can figure out. It's easier to figure out what quirks a system has when you're actually using it.
> 
> For that matter, wonder if I can run it from Wine. :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Alright, good news.  Looks like I was missing bison and texinfo, and things seem to be compiling now.  It'll of course take a long while before it's done tho, so I'm not going to hold my breath.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Bah it error'ed out just as I posted that.  Same deal.  &quot;cannot compute suffix&quot;
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Ok, more updates.  I had mpfr installed but it wasn't finding it, as it turns out.  So now I'm *pretty* sure I have the suffix issue nailed.  Now to wait a couple hrs or whatever and see if it finished through or comes up with more oddball errors ;)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Cool. We'll see what happens. In the meantime, I'll check out the portable edition on my side.
> 
> And I can tell you that if you like compiling things from source, Ubuntu's not really the best distribution for you. The one I use, gentoo, when you tell it to install something, downloads, compiles, and installs the source for you...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> In case you're curious, I downloaded it, started it up, and went into Synaptic, checked all the repositories in the preferences, refreshed, and told it to update everything. Once it's done with the 203 packages or so its updating, I'll see what I can figure out about 4.4.0.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> After doing that, I actually had to expand the size of my coLinux hard drive file; fortunately, the FAQ tells you how to do that.
> 
> Looks like the proper way Ubuntu to install it is to go into software sources -&gt; third party software, add all the Jaunty repositories:
> 
> deb http://us.archive.ubuntu.com/ubuntu/ jaunty main restricted universe multiverse
> deb http://us.archive.ubuntu.com/ubuntu/ jaunty-updates main restricted universe multiverse
> deb http://security.ubuntu.com/ubuntu jaunty-security main restricted universe multiverse
> 
> Then add the third party repositories with gcc 4.4:
> deb http://ppa.launchpad.net/ubuntu-toolchain/ppa/ubuntu jaunty main
> deb-src http://ppa.launchpad.net/ubuntu-toolchain/ppa/ubuntu jaunty main
> 
> Got those from here, btw:
> https://launchpad.net/~ubuntu-toolchain/%2Barchive/ppa
> 
> Ignore the complaints about not being signed. I didn't bother to add the keys. But if you hit refresh gcc 4.4 and g++ 4.4 will be in the list, and you can install both.
> 
> This is mainly for reference, since you already figured out another way to do it...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> &gt;&gt; After doing that, I actually had to expand the size of my coLinux hard drive file; fortunately, the FAQ tells you how to do that.
> 
> Yeah you need at least 6 gigs just to install/compile GCC.  And you need at least 640 megs of total memory also (my install defaulted to 512 -- 256phys/256swap), otherwise the final link stages will fail.  ;)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah. I managed to get pcsx2 and all the plugins installed, so my copy of it is about where yours is; the gui launches, all the plugins are there, and ZeroGs dies when you try to start emulation.
> 
> It's probably because of the interface between Windows and X11, since it was acting like I didn't have a good enough video card.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> To make OpenGL work you need to use a fancier commercial x-window server/client like Exceed.  Using that I've been told, can actually work half decent (tho maybe not for pcsx2 because it has to do so much dynamic texture uploading).
> 
> Not a major concern to me since I can test games to my hearts content with a windows-native exe, and it's (mostly) assured to work the same (notable exception being, ironically, the exception handler) -- but working with the wxWidgets gui and stuff is a different beast.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> True. It just would have been nice for the occassional bizarre differences between Linux and Windows, like Star Ocean.
> 
> It'll be useful for testing compiling, though, and that's all you really need it for...

### Revision 1058

> Break up very long recompiled blocks.
> Perform a branch test before jumping to the next block.
> 

**[sudonim1](https://code.google.com/u/sudonim1/)**
> 
> Ahaha, didn't realise this until after, but this actually fixes an uncounted cycles bug and speeds up games a little.
> 

**[AntiS...](https://code.google.com/u/115985069272412595209/)**
> 
> Ground texture flickering bug in Persona 3 also seems to be fixed.  Way to go.
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> AntiSoul: i believe that was fixed by Gabest a while back.

### Revision 1059

> microVU:
> -fixed problems with branches jumping to incorrect addresses
> -finished implementing clip flag instances
> -started adding operand info to logging (also logs branch jump-to addresses)
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Programm dumps are looking very good now. You decode exactly what the code says.
> Still renders nothing though, except for some SPS in arc the lad (which is an improvement ;) )
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> heh, SPS is indeed better than nothing xD

### Revision 1060

> Nothing much to see here: Removing obsolete NewBM tag made when we did the
> Pg-&gt;Official port.

### Revision 1061

> Branching so i can work on the dmac and commit progressively, given the changes
> will make many plugin interfaces incompatible (already the case for spu2).

### Revision 1062

> Current changes. Spu2 and Sio2 are updated to use the new dmac. currently spu2
> seems to be broken.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Looks good. Of course, ZeroSpu2 will have to be tweaked to match. Good thing I combined the Dma4 &amp; Dma7 routines in it a while back.
> 
> I actually started work on a new interface to the plugins a while back, too; I just never hooked it up. If you look at Pcsx2Api.h, Pcsx2Defs.h, Pcsx2Types.h, and the api folder in common/includes, that's what I'd done so far...
> 

**[gigaherz](https://code.google.com/u/gigaherz/)**
> 
> Heh well, IMO, if we have to change the plugin interface &quot;properly&quot; I'd rather stop using many exports, and instead export one function which would return a struct with function pointers, and even started working on it, but at the moment there were so many changes going on that I'd have had to remake all of it again, so I dropped it (at least for now).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Not a bad idea. When I committed the new interface, I basically made some changes I wanted to make, then left it with the intention that basically, anyone who wanted to make other changes could before we eventually finalized it.
> 
> Main changes I made were:
> I separated out a lot of the stuff that was just lumped together in two files into several. The idea was that you just include whichever file in the api folder is appropriate for the plugin. And I actually like the new separation a lot better on the pcsx2 side as well; seems a little more intuitive.
> 
> I added a function to export the location of the ini folder to the plugins. Right now the plugins are basically guessing that their in the correct directory, and I've had to browbeat them into saving in the right place before on the Linux side. It makes it more flexible, anyways.
> 
> A few plugins gained the ability to freeze and respond to keystrokes. (So that you can, for example, control the volume from the keyboard).
> 
> And I combined the dma functions on the spu2 plugin side. :)
> 
> Oh, and ChickenLiver made some revisions to Sio, both there and in the current api. Though you may have already noticed that...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Replace:
> &quot;
> if(MinDelay&lt;0x7FFFFFFF)
> SetDmaUpdateTarget(MinDelay);
> else
> SetDmaUpdateTarget(10000);
> &quot;
> 
> with:
> SetDmaUpdateTarget(1000);
> 
> to fix lots of freezes ;)
> 

**[gigaherz](https://code.google.com/u/gigaherz/)**
> 
> that's like killing ALL THE TIMINGS, basically.
> if you want to try diff timing factors, look at the BCount/2 :P
> cos I dont' have a damn clue about the iop dma timings maybe it should be /8 or *4 or something like that, but if it's too small or too big, it woudl be unrealistic.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> if((Cores[core].IRQA&gt;=Cores[core].TSA)&amp;&amp;(Cores[core].IRQA&lt;(Cores[core].TSA+0x20)))
> 
> ... shouldn't that be TDA+0x20?
> 
> Also, +20 should only be on DMA reads, not DMA writes.  Doing +20 on write like that breaks lots of games.
> 

**[gigaherz](https://code.google.com/u/gigaherz/)**
> 
> Oh makes sense, shitty memory. I thought it was 0x20 on writes, and 0x1 on reads, guess it's the other way around then xD
> 

**[gigaherz](https://code.google.com/u/gigaherz/)**
> 
> ... and no it's not TDA, cos the &quot;final&quot; value is already in TSA by then, TDA is basically used as a temp variable as it is now, just I was too lazy to remove it from the struct xD
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> if(MinDelay&lt;0x7FFFFFFF)
> SetDmaUpdateTarget(MinDelay);
> else
> SetDmaUpdateTarget(768);
> 
> Better?
> You can't go above 1000 for the second part, causes freezes in like all streaming stuff.
> Changing BCount/2 to something else doesnt help :p

### Revision 1063

> Rough draft of wiki page added through web interface.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I thought I'd be a good idea to actually have Linux compilation instructions up.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Well you thought wrong.  I demand an immediate reversion of this commit!
> 
> In other nearly related news, I noticed the the linux version of pcsx2 fails to find my rom1/erom files.  I guess the path concatenation logic isn't totally linux-friendly after all.  It'll prolly be fixed in the wx branch though, since it's being switched over to entirely wxFileName based.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> If I think about it, I might even fix that in the main branch. It should be easy enough; I was just so used to the warning, it didn't occur to me...

### Revision 1064

> New Iop Dmac: Fixed the problem that killed the dmac timings beyond repair.
> Ateliere Iris now doesn't choke to death anymore, but wild arms still doesn't
> boot. Also fixed the IRQ over-read thingy in spu2, so it's done on reads, not
> writes.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> I got WA5 booting earlier with &quot;SetDmaUpdateTarget(768)&quot;.
> It doesn't work on this version anymore though.
> (And guess what it did when it booted? Yep, the old freezing again :/ )
> 
> OTOH this here indeed fixed the freezing streaming audio in many games.
> 
> -BIOS still doesnt boot
> -Star Ocean 3 has sio issues, memcards die on larger reads

### Revision 1065

> New Iop Dmac: Fixed another timing issue.
> 

**[kenzozus...](https://code.google.com/u/106080313852194205840/)**
> 
> Can't build SPU2-X
> 
> 1&gt;..\spu2replay.cpp(129) : error C2660: 'SPU2irqCallback' : function does not take 3 arguments
> 1&gt;spu2replay.obj : error LNK2001: unresolved external symbol _SPU2interruptDMA4@0
> 1&gt;spu2replay.obj : error LNK2001: unresolved external symbol _SPU2interruptDMA7@0
> 1&gt;spu2replay.obj : error LNK2001: unresolved external symbol _SPU2writeDMA7Mem@8
> 1&gt;spu2replay.obj : error LNK2001: unresolved external symbol _SPU2writeDMA4Mem@8
> 

**[gigaherz](https://code.google.com/u/gigaherz/)**
> 
> Yeah, I know... it's WIP code so I always run in debug/devel mode within vstudio, you will have to manually &quot;exclude from build&quot; the spu2replay.cpp file (it's in Source Files / debug), or wait until my next commit.

### Revision 1066

> New Iop Dmac: I have been too much time without coding spu2-related stuff.
> Forgot that the Memory Access IRQ has a flag to EANBLE it (or disable).

### Revision 1067

> New Iop Dmac: Stop crashes on grandia extreme, and any other game which dmas
> past the end of the spu2 memory.
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> This is still WIP code I suppose so games may have more bugs than normal still or?
> 

**[gigaherz](https://code.google.com/u/gigaherz/)**
> 
> Yep, that's why it's in a branch, and not directly in /trunk/. When it gets fully implemented and working appropiately, it'll be merged into /trunk/ for everyone to enjoy.

### Revision 1068

> New Iop Dmac: (Call me commit-whore or whatever, but I'd rather keep a history
> of my changes)
> Fixed what probably was a bug in my sio2 handlers, because I'm not sure about
> it, I rather have this in a commit on its own.
> Also changed a bit of the spu2-x dma code to use &quot;thiscore&quot; references, and
> renamed all the &quot;thiscore&quot; references to &quot;thisCore&quot;, cos it looks nicer this
> way.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I think you just want to get to 2048 faster so that you can do something special for crossing into the 11-bit range. ;)
> 

**[gigaherz](https://code.google.com/u/gigaherz/)**
> 
> HAHAHA, lol xD not rly, but that's a fun idea actually.
> 
> Actually it's more like i dont' trust my own memory, so id' rather have a step by step history of what i changed, so i know if i fucked up somewhere in the process, and what did i do.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Also, not that I really care much either way really, but if you (or anyone else) wants to keep some rollback/reversion stop points prior to testing another change, you can create a patch of your current changes.  And afterward, if the idea doesn't pan out, revert your code and re-apply the patch.
> 
> I do that a lot for code that's more or less broken (so I don't want to commit it) but needs to be retooled in a significant manner to get it the way I'd like.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> ... but of course when it's in a branch it doesn't really matter if the code is semi-broken or not.  So being a commit whore is acceptable. :p
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> so when giga gets &quot;unlazy&quot; he turns into a &quot;commit-whore&quot; :p
> 

**[gigaherz](https://code.google.com/u/gigaherz/)**
> 
> pretty much yeah
> 

**[gigaherz](https://code.google.com/u/gigaherz/)**
> 
> [and it seems I also a double-poster...]
> 
> basically my reason is: my memory sucks, so I dont' know when will I forget whe I did before, so I better keep a history I can check, and also I never know when will I lose my unlazyness, so I better commit often so that there's as few uncommited changes as possible.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> No problem with that; just glad this code's being worked on.
> 
> Just as long as we have it working with ZeroSPU2 before it's merged, anyways...

### Revision 1069

> wxGui branch: Holy crap!  I converted it to unicode!  This was an absolutely
> maddening experience. [also: Merged with /trunk]
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Hi ho, Hi ho.  It's off to linux I go.

### Revision 1070

> microVU:
> -Finished operand logging, so microprogram logs are very detailed.
> -Apparently XGkick specifies the address divided by 16 (thats how zerorecs
> handles it), so now microVU does the same thing.
> -Zerorecs also saves '(PC+16)/8' instead of 'PC+16' in BAL/JALR instructions, so
> I did the same with microVU...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Arc the Lad now has it's blue background back. The SPS look the same still.
> At this point I'd be glad if it showed a few more of those.
> It looks like they originate from about 10 polys only :p
> 
> Anyway, the logging will help lots.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Wow, html logging.  That's exceedingly fancy.

### Revision 1071

> pcsx2:
> - fixed the 5 warnings in hacksDlg.cpp
> 
> microVU:
> - major changes to microprogram logging. logs are now in html format with color-
> coding, hyperlinks to branch addresses, horizontal rules separating blocks,
> etc...
> - made mmx reg usage for VI regs toggable (off by default now)
> - minor changes
> 

**[Nne...](https://code.google.com/u/107875391649154715831/)**
> 
> You removed SUPERVU_XGKICKDELAY from zeroRec? Why?
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> I was just thinking the same thing, it is commented to why its needed :p
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Prolly slipped in? :p
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> the SUPERVU_XGKICKDELAY change was slipped in by mistake. :p
> forgot to uncheck iVUzerorec.cpp :(

### Revision 1072

> wxGui: Doesn't *quite* compile in Linux, but it's close.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> DevCon::WriteLn( Color_Cyan, g_pbuf );
> DevCon::WriteLn( Color_Cyan, &quot;%s&quot;, params g_pbuf );
> 
> Either of these should work fine, with the first one being more efficient/direct.  Does GCC generate a warning/error for it the first one?
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh, it thought it was &quot;ambiguous&quot;. As with a lot of these things, the more verbose it is, the better gcc likes it.
> 
> IopHw.cpp:673: error: conversion from 's8 [1024]' to 'const wxString' is ambiguous
> /usr/include/wx-2.8/wx/string.h:692: note: candidates are: wxString::wxString(wxChar, size_t) &lt;near match&gt;
> /usr/include/wx-2.8/wx/string.h:682: note:                 wxString::wxString(int) &lt;near match&gt;
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Crap, that's a problem with wxWidgets code. :(
> 
> I'm also having similar ambiguity issues with the wxCharBuffer on MSVC (dunno yet if gcc has the same problem).  Although in this case I'm really not sure how &quot;s8[1024]&quot; is even a 'near' match for (int).  It's an array!  How can it match to an int? &gt;_&lt;
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Perhaps it thinks we want to print out an array of numbers rather then a string? I don't know. GCC just likes to find any possible misinterpretation of things and complain about it.
> 
> In case you're curious, the errors I left it with were:
> AppConfig.cpp:92: error: conversion from 'const wchar_t [11]' to non-scalar type 'wxFileName' requested
> AppConfig.cpp:92: error: conversion from 'const wchar_t [11]' to non-scalar type 'wxFileName' requested
> 
> and this one:
> 
> main.cpp:125: error: no matching function for call to 'AppConfig::LoadSave(IniLoader)'
> ./../Config.h:187: note: candidates are: void AppConfig::LoadSave(IniInterface&amp;)
> main.cpp: In member function 'virtual int Pcsx2App::OnExit()':
> main.cpp:138: error: no matching function for call to 'AppConfig::LoadSave(IniSaver)'
> ./../Config.h:187: note: candidates are: void AppConfig::LoadSave(IniInterface&amp;)
> 
> Once I got to the latter, I just decided I'd rather deal with it when I was more awake and committed what I had...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Actually I'm wrong.  There are two versions of WriteLn now.  One takes wxString, and one takes char*.  wxString deals in wchar_t only (aka wxChar in unicode), and so there is no suitable match for char[] -&gt; wxString conversions.
> 
> So in this case gcc has failed to determine char* as a match for s8[1024] (wtf?), and is instead intent on using wxString instead, for which there is clearly no suitable match. -_-
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, and wxT doesn't work on variables, so I figured this was the easiest way around it.
> 
> In any case, I'm off to bed...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> The problem is fixed by changing s8's to char, or by changing our s8 typedef to be 'char'.  Turns out that 'char' and 'signed char' are not interchangeable types, and currently:
> 
> s8 is a typedef for int8_t, and int8_t is a typedef for signed char.
> 
> As far as we can tell this is some kind of provision for 1's compliment cpus (and no, there haven't been any made in a long long time as far as we can tell).
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Just so you know, I have most of the errors fixed now on my end.  I'm just fiddling around with some other little things and cleanups, and will commit within an hour or two.

### Revision 1073

> Fix xgkick delay mistake
> 

**[cottonvibes](https://code.google.com/u/cottonvibes/)**
> 
> hurray ;p
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Awesome work, eh?
> Go me! .. lol :P

### Revision 1074

> GSdx: fixed  Issue 182  (narrowed the neq alpha test range to +/-0.4f/255, scream
> if something broke), and re-enabled something to make DATE faster (counting
> min/max of the vertices outperforms stencil buffer clearing when there are many
> small primitive batches).
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> damn, commited my old vcproj...
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Why have you deleted DVD9 NTSC GoW Crc?
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Sorry CRCs on place but game's green again
> 

**[Autor...](https://code.google.com/u/116124204712935590418/)**
> 
> Very sorry again just started the game from run-&gt;Execute, normal start if fine
> 

**[toammar2...](https://code.google.com/u/117829921310789617886/)**
> 
> Thanks Gabest .... It Is work Fine

### Revision 1075

> GSdx: just restoring the vcproj from two revisions ago...
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> Hmm...
> Sadly, it doesn't fixes Castlevania shadows issue.
> But, I guess, it shouldn't, lol.
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> not really :P
> 

**[zantezuken](https://code.google.com/u/zantezuken@gmail.com/)**
> 
> No, lol, I don't mean GSdx_vs2008.vcproj commiting, I mean previous rev changes, lol &gt;_&gt;
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Speeds up a few games, but breaks breath of fires dq menu items :/
> Tested a whole lot of hard to render games, and all the others are fine.
> 
> GS dump for the bof bug:
> http://www.sendspace.com/file/8zkoi8
> 
> Hope you can solve this one ;)

### Revision 1076

> GSdx: more alpha test magic
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Yep, fixed BoF.
> That was quick :)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> maybe you can code it with like &quot;clip( rand()*0.8/256 ...&quot;  then you can just put a clause in somewhere &quot;if image is missing geometry, restart emulation repeatedly until it works.&quot;  ;)
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> lol
> 

**[kaboo...](https://code.google.com/u/111944010716730297351/)**
> 
> O_o rofl jake, feeling evil today? XD
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> FF12 optimization version??   FF12 speed increased 15~20%.....
> now it is almost fully speed on my N6600 video card, nice work.
> but other games no change....
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> ff12 also uses DATE on the character shadows, that's faster now
> 

**[Dhalai.L...](https://code.google.com/u/107600255161559347973/)**
> 
> Nice job then. :)

### Revision 1077

> microVU:
> - fixed a bug in the logging system causing incorrect branch-to addresses.
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> I don't know much about your code yet. But will microVU work when I comment out the two define in Pcsx2Config ?
> I can say that it boot fine in FFX, but the graphic is...not fine, we still need, err, more stuff :D, but anyway, great works

### Revision 1078

> wxGui Branch: [Linux] Fixes for various warnings and errors.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Because of some complications inherent to how gcc does things, I'm going to &quot;flatten&quot; some of the directory structures in places.  The first one was the NewGUI folder.  I've noticed that it just makes it a lot easier to get header file references to resolve correctly, and thus should help simplify the build system.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Gah!  Just to complicate things, I'm using CodeBlocks now (and it's really nice), but it *wants* code divided out into folders.  It works better that way.  So I'm thinking I might revert on my idea of flattening directories and do the opposite and add a little more depth.
> 
> Admittedly I like the idea of having a bit more folder depth.  Drives me nuts for example having all the EE/IOP/DMAC(vif/gif/sif) stuff in the pcsx2 main folder.  I haven't done it up to now because I've known it'll cause havoc on the already messy header include problems on linux.  But so far using codeblocks I've had none (I was in fact able to set it up much the same way I configured the MSVC side, so that it dynamically figures out the SvnRoot and ProjectRoot, and sets all the necessary include folders from that -- only ends up being like four in total).
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Omg!  I got it compiling and running in linux!  I did it, I did it!
> 
> Master!  The Plane!  The Plane!
> 
> ... most of the existing dialogs look like crap though, and the ini file location picker prolly needs work too.  But besides that, it compiles and runs.  I'll sort it out and get it committed momentarily.
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> Oh my, great works Jake.
> May I expect a Pcsx2's wxWidget release in next few days :D
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I'm all for folder depth, really. It was just frustrating trying to tweak the autobuilds sometimes. Especially since having the common folder on a lower level then the actual makefile was really messing with things...

### Revision 1079

> wxGui branch: [linux] Added workspaces and projects for Code::Blocks IDE.  Main
> workspace is currently located in pcsx2/linux/  (will move it to a top level
> later), and only Pcsx2/zlib projects are tested (and working!).  Haven't gotten
> to any plugins yet.
> 
> The CodeBlocks project is tested for Debug builds only, and will generate the
> executable binary to /yoursvnroot/bin/ [same as the MSVC/Win32 build does].
> 
> * Note: The 'regular' build script is currently broken and I haven't a darnedest
> clue how to fix it, since my knowledge of Automake doesn't extend past the end
> of this sentence.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I also fear that I may have broken Win32 builds with this commit.  I'm too damn tired to test it.  It'll have to wait until tomorrow. :P
> 
> I'm out for the next 6 hrs!
> 

**[ntcong.it](https://code.google.com/u/ntcong.it/)**
> 
> Hey, I can say that Pcsx2 still compile and run fine in Vista, I wonder if it help you something.
> No dialog work yet :), only the Patches dialog
> 

**[federelli](https://code.google.com/u/federelli@gmail.com/)**
> 
> Code::Blocks at last!! :D
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I'll try to fix the build scripts, but honestly, if we're using Code::Blocks now, I won't worry too much about it. We could always just require use of Code::Blocks. I wasn't too happy with the current build system anyways, and if using Code::Blocks works better, I'm all for it.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I tend to agree.  Code::Blocks just makes it very easy to compile a project like pcsx2 (since pcsx2 really doesn't need all the cross-platform fanciness of Configure anyway), and it's not a bloated dev tool.  A full installation [minus the dev/debug build stuff] was like a ~6 megs download or something.
> 
> I wouldn't mind having an IDE-independent makefile still, but the current automake system has issues with resolving header files correctly, which complicates its setup considerably .. and I think it'd have to be redesigned from the ground up to fix that.

### Revision 1080

> wxGui branch: [linux] Added soundtouch and bzip2 projects for Code::Blocks, and
> fixed up Release mode build targets for pcsx2/zlib.

### Revision 1081

> wxGui branch: [linux] Minor fixes to the GUI -- Ok/Cancel buttons line up where
> they should now. :)
> CodeBlocks Project Changes:
> * Fixed some absolute folder specifications (/home/pubuntu/) which went
> unnoticed.
> * Enabled Precompiled header support (speeds up compilation about 40% for me).

### Revision 1082

> wxGui: Start work on a Speed Hack dialog. Update the Game Hack dialog.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> As you can probably tell, not everything is working in the new dialog box yet.
> 
> I wanted to get it in place, though.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Also!  Pseudonim pointed out that codeblocks has a makefile exporter.  Haven't had a chance to pay with it to see if/how well it generates working makefiles, but it might be a nice easy way of giving people access to makefiles that are not dependent on codeblocks.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I'll have to look at that. I'd like to leave some way to compile it from a command line for Linux distributions that are source-based.
> 
> And I did all the work on this commit in codeblocks, btw. It isn't that difficult of a transition; the editor widget that codeblocks uses is scintilla, and Scite, the text editor I have been using, was originally developed to demonstrate scintilla.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And the main things currently wrong with the speedhack dialog, incidentally, would be that the sliders won't move, the text below them doesn't change, and the text on the right isn't lined up well.
> 
> Since the dialog boxes aren't exactly hooked up yet anyways, not that big of a deal.

### Revision 1083

> Merged drk||Raziel's &quot;BTS Manual Protection&quot; enhancement for the vtlb into
> /trunk, and combined it with Pseudonim's &quot;Manual Block Clear&quot; enhancement for an
> ideal two-phase protection system.
> 
> Most things should be a bit faster with this new system.  The system is more
> balanced than the previous one, in that it provides a better overall performance
> across most games, but some specific FMVs (like Disgaea 2's) will be a bit
> slower.  On the other hand, others like DQ8 and Kingdom Hearts 2 FMVs get a big
> speedup.  Almost all in-game stuff should be either the same or faster now.
> 
> Set a bunch of ignores for TortoiseSVN users, as suggested in  Issue 166 .
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> Great big revision
> 

**[Zeydl...](https://code.google.com/u/115604604172626803806/)**
> 
> Could I ask you to use unix slashes in includes :-).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Already got it...
> 

**[masataka...](https://code.google.com/u/108259571766098064363/)**
> 
> Load Star Ocean 3, run into some monster so that battle stuff loads -&gt; crash (TLB miss).
> 
> 100% reproducible.
> 
> Doesn't happen with r1083, does still happen with r1088.

### Revision 1084

> All right, now that's just silly... (Fix Linux compilation.)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I could have just fixed the include, but since it wasn't actually neccessary...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> oh that slipped in from the merge.  Drk does everything in his power to break linux. :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I've noticed. :(
> 
> This was one of these cases where it took me more time to shove aside all the minor changes in my local copy then to make the commit, though. Since I'd been focusing on wxGui for a bit, forgot I had any.
> 
> I was planning to do the Advanced dialog next, but got sidetracked. I should probably fix up those sliders first, anyways...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> You should see the code branch I merged..  Drk added windows.h to a couple files, added GetAsyncKey() to the Iop Counters, etc.  Just loads of Win32-specific everywhere. :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Yeah, I've looked at the vtlb-exp branch, which started off with a commit that said &quot;This breaks Linux&quot;, and has Windows stuff everywhere. I saw that commit just after having woken up within half an hour or so, and thought it'd been done to the main branch, and had a whole bunch of work ahead of me.
> 
> Realised I was wrong within an hour or so, but not before making a comment to refraction about it (That was about the time we were both doing all sorts of Vif Unpack changes)...

### Revision 1085

> Bugfix for r1083.  [Don't ask me what I was thinking when I wrote &gt;&gt;10 instead
> of &gt;&gt;12]

### Revision 1086

> Improved SSE detection:
> 
> * SSE3 detection via cpuid implemented.  [fixes Linux -- the force_sse3 option
> should no longer be needed!]
> 
> * Instruction tests are now done for SSE3, SSE4, and SSE4.1 to confirm cpuid
> results (I doubt this is necessary, but the old code did it for SSE3, so I
> figured I'd keep it and log results anytime an inconsistency is detected).
> 
> * SSE4.2 and SSE4a detection added.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Linux still can't do instruction tests, but they shouldn't be necessary anyway, so I think we're fine to ditch the forced SSE3 thing entirely. :)  CPUID should like never be wrong, and if it is then the cpu in question is defective and probably not something we should be debugging our code for anyway. ;)
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Also the SSE4 was supposed to read: SSSE3.  There is no such thing as SSE4.  Yay, just more confusion to add to the rift of SSSE3. &gt;_&lt;
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Mostly looks good, but something's a bit funky with the cpu clock info. Here's what it looked like before for me:
> x86Init:
> CPU vendor name =  AuthenticAMD
> FamilyID  =  2
> x86Family =  AMD Athlon(tm) 64 X2 Dual Core Processor 5600+
> CPU speed =  2.902 Ghz
> Cores     =  2 physical [2 logical]
> x86PType  =  Standard OEM
> x86Flags  =  178bfbff 00002001
> x86EFlags =  ebd3fbff
> 
> Features:
> Detected MMX
> Detected SSE
> Detected SSE2
> Detected SSE3
> Not Detected SSSE3
> Not Detected SSE4.1
> 
> Extended AMD Features:
> Detected MMX2
> Detected 3DNOW
> Detected 3DNOW2
> 
> and here's what it looks like now:
> x86Init:
> CPU vendor name =  AuthenticAMD
> FamilyID  =  2
> x86Family =  AMD Athlon(tm) 64 X2 Dual Core Processor 5600+
> CPU speed =  1.742 Ghz
> Cores     =  2 physical [2 logical]
> x86PType  =  Standard OEM
> x86Flags  =  178bfbff 00002001
> x86EFlags =  ebd3fbff
> 
> Features:
> Detected MMX
> Detected SSE
> Detected SSE2
> Detected SSE3
> Not Detected SSSE3
> Not Detected SSE4.1
> Not Detected SSE4.2
> 
> Extended AMD Features:
> Detected MMX2
> Detected 3DNOW
> Detected 3DNOW2
> Not Detected SSE4a
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And, for reference, here's my real cpu info:
> # cat /proc/cpuinfo
> processor	: 0
> vendor_id	: AuthenticAMD
> cpu family	: 15
> model		: 107
> model name	: AMD Athlon(tm) 64 X2 Dual Core Processor 5600+
> stepping	: 2
> cpu MHz		: 2900.235
> cache size	: 512 KB
> physical id	: 0
> siblings	: 2
> core id		: 0
> cpu cores	: 2
> apicid		: 0
> initial apicid	: 0
> fpu		: yes
> fpu_exception	: yes
> cpuid level	: 1
> wp		: yes
> flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ht syscall nx mmxext fxsr_opt rdtscp lm 3dnowext 3dnow rep_good pni cx16 lahf_lm cmp_legacy svm extapic cr8_legacy 3dnowprefetch
> bogomips	: 5800.47
> TLB size	: 1024 4K pages
> clflush size	: 64
> cache_alignment	: 64
> address sizes	: 40 bits physical, 48 bits virtual
> power management: ts fid vid ttp tm stc 100mhzsteps
> &lt;repeated a second time for the other core&gt;
> 

**[Ami.Mizu...](https://code.google.com/u/102387365986074676556/)**
> 
> Well PCSX2 CPU clock speed detection has always been a bit off and also got the typical problem many other software have, it reports my overclocked CPU as 4.5GHz rather than 4.0GHz due to I'm using 8x CPU multiplier and not the default 9x. But these are things that doesn't matter IMO. :p
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Quite true, and I just realised that I still have some funky stuff I need to undo in my local copy, anyways, so that might take care of it. We'll see.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> I tried to speed up the cpu clock detection, but I didn't think about it too hard.. just reduced the test time from 1 second to 0.6 seconds.  I forgot to change the fractional divisor to accommodate.
> 
> What Pcsx2 measures is your CPU's actual instruction throughput, as according to your rdtsc.  But really for it to work well it needs to have single-core processor affinity and stuff (which we don't do).
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> 2900.235 * 0.6 = 1740.141, so that sounds about right.
> 
> And I'm undone all my funky changes. I was testing a few things with all forceinlines turned into regular functions...

### Revision 1087

> Fixed a bug in the cpu mhz detection introduced in the prev revision, and
> improved the algo to be much quicker and generally more accurate than before
> (and with luck AMDs will agree!)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Looks good. 2899 Mhz is close enough to 2900 Mhz in my book...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Also works fine on my cpu. Startup is lots faster :)

### Revision 1088

> Get rid of duplicated code in PS2Etypes.h. :)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Oh, and I got rid of the force options in the configuration, since Jake's changes made them unneccessary.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Hmm... an extra */ crept in. At the end of a line that's commented out with //, it should be harmless, though.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I also accidentally reverted the change to jASSUME. That'll be taken care of.

### Revision 1089

> Fixed bugs in BTS instruction emitters, and working on fixing bugs in BTS memory
> protection.

### Revision 1090

> Some unpack fixes/changes

### Revision 1091

> Reverted BTS due to unexpected complications, but retained a minor optimization
> we developed during the BTS experiment. :)

### Revision 1092

> Darned fungly header file dependencies, broke compilation in dev/release builds.
> &gt;_&lt;

### Revision 1093

> *experimental* Added forced block splitting at 4k code boundaries in PS2 memory.
> This fixes issues with frequent recompilation of certain uncounted manual
> blocks, and also allows for us to greatly simplify the memory protection and
> recompiler block management code, but *may* have performance penalties under
> specific conditions.  So I've added a verbose log message to Devel builds so
> that we can look for any problem games that might invoke more than their fair
> share of tiny block splits.
> 

**[gabest11](https://code.google.com/u/gabest11/)**
> 
> if (startpc != 0x81fc0 &amp;&amp; manual_counter[inpage_ptr &gt;&gt; 12] &lt;= 2 + (rand() &amp; 3))
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> How's performance and stability on this revision?  If things seem good then we can go in and simplify some of our code regarding cross-page code blocks.  I don't want to do that unless this mod seems a keeper.
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> So far so good. Speed is slightly better than before the BTS try i some games.
> Compatibility seems fine. Games so far don't print too many &quot;Pagesplit&quot; messages.
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Ok, that's about what I was seeing also.  And really a game would have to *hammer* a pagesplit for it to be a noticeable speed hit, and that's both extremely unlikely and would still not be as significant as BTS's impact on many FMVs.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Main example I've seen so far of a game spamming Pagesplits is Baroque, and that's mainly at the start of the game. Still seems reasonably fast, though.

### Revision 1094

> Fixed a typo in the SIO2 hardware read interface: SIO2_getSend1 and getSend2 had
> inverted switch cases (probably been there for years).
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> bored tonight jake? lol
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> The hard part of course was determining if it was intentional or not. ;)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> ah well itll probably solve some of mattmenke's problems, or make them worse, so we will soon find out :)
> 

**[crushtes...](https://code.google.com/u/113612106675295778459/)**
> 
> or make project zero 2-3 work (and that ofcourse was a joke :P)
> 

**[refraction](https://code.google.com/u/refraction/)**
> 
> stranger things have happened, fixing the clock made MGS3 work :p
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> It truly fixed some issue

### Revision 1095

> Committing various cleanups I'd put aside at one point or another...

### Revision 1096

> Fixed some 'too many newlines' bugs in the Console namespace.

### Revision 1097

> wxGui: Type the letter 'L' a whole bunch of times.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> And accidentally included two files that haven't been committed yet in the project. Oh well, can always correct that later.

### Revision 1098

> wxGui: Add two dummy files, to make codeblocks happy.

### Revision 1099

> Rushed my prev commit.  Here's some basic thing, only much less broken and
> crappy.  (fixes double-spaced emuLog.txt file contents)
> 

**[rodiablo...](https://code.google.com/u/100226718327213712404/)**
> 
> Sorry to ask you this, Jake. But... are you finished here? Or do you plan to commit something else? I dont want to bother you, it's just a question. ^^
> 

**[jfre1...](https://code.google.com/u/104548784154475553315/)**
> 
> Strange question rod........
> 

**[rodiablo...](https://code.google.com/u/100226718327213712404/)**
> 
> he rushed his previus commit, that's why I asked :P

### Revision 1100

> R3000air: More work on a new IOP memory system, added re-written IopHwRead
> functions.
> 

**[junr...](https://code.google.com/u/113925754482480695763/)**
> 
> Jake, I think you are a iron man :P

### Revision 1101

> minor microVU changes

### Revision 1102

> Some work on CDVD.cpp. Slight change to the branch statements in
> Interpreter.cpp. Restore a change to Pcsx2Defs.h that got reverted.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> One of my changes ended up being reverted before committing because it would have broke backwards savestate compatibility. I'm starting to save up those changes, so I can do them all at once, sometime when savestate compatibility has broken anyways...
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> Some of the stuff in CDVD.h should probably be moved to a CDVD_Internal.h or something, since it's not stuff that any other code in Pcsx2 would ever care to use.  That's why I never bothered to stick it in CDVD.h earlier.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Probably a good idea. I had been thinking about that when I realized that if I wanted to create a enum for the sCmd values that it'd overwhelm the rest of the header. Main reason why I didn't create said enum was that I didn't feel like typing out 69 or so names...

### Revision 1103

> Bugfix for recent cleanups: SetResultSize was defined with different behaviors
> in two separate files, without being static. Depending on the whims of the wind,
> MSVC would sometimes pick the one from CDROM and link it into CDVD, overriding
> CDVD's version, and resulting in complete emulation failure.

### Revision 1104

> R3000air: Updated branch to latest /trunk.
> 

**[heatbla...](https://code.google.com/u/102827606570879571472/)**
> 
> WOW! Over 20 SVNs for a few days... Guys, you surely work hard... don`t overdo it. It`s 1st of May - the day of the work so have a break (have a KitKat)

### Revision 1105

> Begin work on renovating the Null plugins. (On the Linux side, anyways, though
> some of that will spill over to the Windows side.) Starting with FWnull.
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Not sure if the Windows version of this till compiles, though I did update the one file name that had changed. I'll check later. Practically no one builds these on the windows side except for official builds anyways.
> 
> I'm mainly doing this because a number of the null plugins and some of the older plugins have really bad build systems, and do weird things, like splitting the plugin into two files.
> 
> I want the null plugins to be good bases to build working plugins on.
> 
> And, no, my work on FWnull isn't done.

### Revision 1106

> Helps if I have FW.cpp in there. :(
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> That's the trouble when you're renaming, deleting, and adding a bunch of files. It's easy to miss one...
> 

**[ramapcsx2](https://code.google.com/u/ramapcsx2/)**
> 
> Nice idea. I'm fairly sure you're the first to look at this in years ;)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> Thanks. And given that I changed 2004 to 2009 in the copyright, probably.
> 
> And the basic plan is to modernize the build systems of each of the null plugins, convert them to C++, and straighten out the source a bit while doing it.
> 
> Once that's done, I'll start looking at some of the older plugins that are still in use. (Like the linuz iso plugin. Most of the things I fixed in FWnull are problems in linuz as well...)
> 
> I think it'd be nice to have them have enough code in them that you could honestly take it and start making a plugin relatively easily, too. If I get really carried away, I might even add null plugins that don't currently exist. GSnull might be fun...

### Revision 1107

> That's USBnull down. (And yes, I'm aware the dialog boxes for USBnull &amp; FWnull
> are incorrect. For now, I just told it to use the incorrect one that was already
> in the plugin.)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I was able to reuse a bunch of changes I already made in FWnull for USBnull; the one was clearly originally copied from the other.
> 
> Why they both have dialog boxes intended for Dev9 is beyond me, though.
> 

**[hondza...](https://code.google.com/u/116527349478163999531/)**
> 
> More error exist. :(
> 

**[Jake.Stine](https://code.google.com/u/Jake.Stine/)**
> 
> &gt;&gt; Why they both have dialog boxes intended for Dev9 is beyond me, though.
> 
> Because Dev9 was probably made first. ;)
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> I could see that if Dev9null had a dialog box...

### Revision 1108

> I don't even wan to know how these got deleted during the commit...
> 

**[arcum42](https://code.google.com/u/arcum42@gmail.com/)**
> 
> want, rather. I have lunch waiting, so was typing fast.

### Revision 1109

> And there goes SPU2null. This one deserves a lot more work, though. A real gui
> and backporting all the changes I made to ZeroSPU2, for starters. (And again,
> Windows may or may not compile for it. Looking at the Visual C++ file, I'm
> pretty sure it already wasn't compiling.

### Revision 1110

> And that's CDVDnull. Given how bare