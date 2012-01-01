The tenyr simulator (`tsim.c`) simulates the tenyr [[machine]], reading output files produced by the [[assembler]].

`tsim --help` produces the following usage description :

    Usage:
      ./tsim [ OPTIONS ] imagefile
      -a, --address=N       load instructions into memory at word address N
      -s, --start=N         start execution at word address N
      -f, --format=F        select input format ('binary' or 'text')
      -v, --verbose         increase verbosity of output
      -h, --help            display this message
      -V, --version         print the string 'tsim version 1906f89'

where the version number is of course subject to change (in this example it refers to [commit 1906f89](https://github.com/kulp/tenyr/commit/1906f89)).
