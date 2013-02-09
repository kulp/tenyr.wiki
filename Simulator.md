The tenyr simulator (`tsim.c`) simulates the tenyr [[machine]], reading output files (generally, `.texe` files) produced by the [[assembler]].

`tsim --help` produces the following usage description :

    Usage: ./tsim [ OPTIONS ] image-file
    Options:
      -@, --options=X       use options from file X
      -a, --address=N       load instructions into memory at word address N
      -d, --debug           start the simulator in debugger mode
      -f, --format=F        select input format (obj, raw, text)
      -n, --scratch         don't run default recipes
      -p, --param=X=Y       set parameter X to value Y
      -r, --recipe=R        run recipe R (see list below)
      -s, --start=N         start execution at word address N
      -v, --verbose         increase verbosity of output

      -h, --help            display this message
      -V, --version         print the string `tsim version v0.5.0-30-gaf676aa'

    Available recipes:
      abort: abort() on illegal instruction or memory address
      pause: wait for keystroke on illegal instruction or memory address, then exit
      prealloc: preallocate memory (higher memory footprint, maybe faster)
      sparse: use sparse memory (lower memory footprint, maybe slower)
      serial: enable simple serial device and connect to stdio
      sdlvga: enable SDL VGA emulation
      sdlled: enable SDL 7-segment display emulation
      nowrap: stop when PC wraps around 24-bit boundary
      plugin: load plugins specified through param mechanism
    Default recipes:
      sparse serial nowrap plugin 

If tenyr is compiled without `SDL=0` (default behaviour is to compile with SDL enabled) in an environment with the upcoming SDL 2.0 available, the `sdlvga` and `sdlled` recipes above will be available, and will produce something like the following display (command line `./tsim -rsdlled -rsdlvga -rpause ex/bm_mults.texe`).

![SDL 2.0 sdlled and sdlvga recipes with bm_mults.texe](http://kulp.ch/tenyr/rsrc/bm_mults.png)
