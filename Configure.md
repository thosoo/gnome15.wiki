``` sh
[thaison@localhost gnome15]$ ./configure --help
`configure' configures gnome15 0.11.0 to adapt to many kinds of systems.

Usage: ./configure [OPTION]... [VAR=VALUE]...

To assign environment variables (e.g., CC, CFLAGS...), specify them as
VAR=VALUE.  See below for descriptions of some of the useful variables.

Defaults for the options are specified in brackets.

Configuration:
  -h, --help              display this help and exit
      --help=short        display options specific to this package
      --help=recursive    display the short help of all the included packages
  -V, --version           display version information and exit
  -q, --quiet, --silent   do not print `checking ...' messages
      --cache-file=FILE   cache test results in FILE [disabled]
  -C, --config-cache      alias for `--cache-file=config.cache'
  -n, --no-create         do not create output files
      --srcdir=DIR        find the sources in DIR [configure dir or `..']

Installation directories:
  --prefix=PREFIX         install architecture-independent files in PREFIX
                          [/usr/local]
  --exec-prefix=EPREFIX   install architecture-dependent files in EPREFIX
                          [PREFIX]

By default, `make install' will install all the files in
`/usr/local/bin', `/usr/local/lib' etc.  You can specify
an installation prefix other than `/usr/local' using `--prefix',
for instance `--prefix=$HOME'.

For better control, use the options below.

Fine tuning of the installation directories:
  --bindir=DIR            user executables [EPREFIX/bin]
  --sbindir=DIR           system admin executables [EPREFIX/sbin]
  --libexecdir=DIR        program executables [EPREFIX/libexec]
  --sysconfdir=DIR        read-only single-machine data [PREFIX/etc]
  --sharedstatedir=DIR    modifiable architecture-independent data [PREFIX/com]
  --localstatedir=DIR     modifiable single-machine data [PREFIX/var]
  --libdir=DIR            object code libraries [EPREFIX/lib]
  --includedir=DIR        C header files [PREFIX/include]
  --oldincludedir=DIR     C header files for non-gcc [/usr/include]
  --datarootdir=DIR       read-only arch.-independent data root [PREFIX/share]
  --datadir=DIR           read-only architecture-independent data [DATAROOTDIR]
  --infodir=DIR           info documentation [DATAROOTDIR/info]
  --localedir=DIR         locale-dependent data [DATAROOTDIR/locale]
  --mandir=DIR            man documentation [DATAROOTDIR/man]
  --docdir=DIR            documentation root [DATAROOTDIR/doc/gnome15]
  --htmldir=DIR           html documentation [DOCDIR]
  --dvidir=DIR            dvi documentation [DOCDIR]
  --pdfdir=DIR            pdf documentation [DOCDIR]
  --psdir=DIR             ps documentation [DOCDIR]

Program names:
  --program-prefix=PREFIX            prepend PREFIX to installed program names
  --program-suffix=SUFFIX            append SUFFIX to installed program names
  --program-transform-name=PROGRAM   run sed PROGRAM on installed program names

System types:
  --build=BUILD     configure for building on BUILD [guessed]
  --host=HOST       cross-compile to build programs to run on HOST [BUILD]

Optional Features:
  --disable-option-checking  ignore unrecognized --enable/--with options
  --disable-FEATURE       do not include FEATURE (same as --enable-FEATURE=no)
  --enable-FEATURE[=ARG]  include FEATURE [ARG=yes]
  --enable-silent-rules   less verbose build output (undo: "make V=1")
  --disable-silent-rules  verbose build output (undo: "make V=0")
  --enable-maintainer-mode
                          enable make rules and dependencies not useful (and
                          sometimes confusing) to the casual installer
  --enable-shared[=PKGS]  build shared libraries [default=yes]
  --enable-static[=PKGS]  build static libraries [default=yes]
  --enable-fast-install[=PKGS]
                          optimize for fast installation [default=yes]
  --enable-dependency-tracking
                          do not reject slow dependency extractors
  --disable-dependency-tracking
                          speeds up one-time build
  --disable-libtool-lock  avoid locking (might break parallel builds)
  --enable-driver-kernel  Enable Kernel driver support (requires pyinputevent
                          and lg4l kernel drivers).
  --enable-driver-g19direct
                          Enable G19Direct driver support.
  --enable-driver-g930    Enable G930 headset driver support
  --enable-driver-g15direct
                          Enable G15 direct driver support (requires libg15).
  --enable-systemtray     Enable System Tray panel integration.
  --enable-indicator      Enable Ubuntu Indicator integration.
  --enable-gnome-shell-extension
                          Enable Gnome Shell extension.
  --enable-icons-awoken   Build and deploy awoken icons.
  --enable-icons-mono     Build and deploy monochrome icons.
  --enable-plugin-background
                          Enable Background plugin.
  --enable-plugin-cairo-clock
                          Enable Cairo Clock plugin.
  --enable-plugin-clock   Enable Simple Clock plugin (plugin used in website
                          example).
  --enable-plugin-fx      Enable Special Effects plugin.
  --enable-plugin-g15daemon-server
                          Enable G15Daemon Server plugin (network server with
                          protocol compatible with g15daemon, allows g15daemon
                          scripts to be used when it is not installed).
  --enable-plugin-macro-recorder
                          Enable Macro Recorder plugin.
  --enable-plugin-macros  Enable Macro Display plugin.
  --enable-plugin-profiles
                          Enable profile selector plugin.
  --enable-plugin-menu    Enable Menu plugin.
  --enable-plugin-mounts  Enable Mounts plugin.
  --enable-plugin-mpris   Enable MPRIS plugin. Displays currently playing
                          media players that support MPRIS
  --enable-plugin-notify-lcd
                          Enable Notify LCD plugin. Takes over as notification
                          daemon and displays messages on LCD, blinks keyboard
  --enable-plugin-panel   Enable Panel plugin. Reserves area of screen for
                          other plugins to display permanent information
  --enable-plugin-screensaver
                          Enable Screensaver plugin. Displays mesage and dims
                          keyboard when desktop screesaver is activated
  --enable-plugin-stopwatch
                          Enable Stopwatch plugin. Dual mode, dual timer
                          stopwatch
  --enable-plugin-mediaplayer
                          Enable Media Player plugin. Requires GStreamer
  --enable-plugin-weather Enable Weather plugin. Requires additional backend
                          plugin such as weather-noaa
  --enable-plugin-weather-noaa
                          Enable NOAA support for the Weather plugin.
  --enable-plugin-weather-yahoo
                          Enable Yahoo support for the Weather plugin.
  --enable-plugin-indicator-messages
                          Enable Indicator Messages plugin.
  --enable-volume         Enable ALSA volume monitor plugin. Requires
                          python-alsaaudio
  --enable-plugin-rss     Enable RSS feed plugin. Requires python feedparser
  --enable-plugin-sysmon  Enable System Monitor plugin. Recommends python gtop
  --enable-plugin-processes
                          Enable Processes plugin. Recommends python gtop
  --enable-plugin-debug   Enable Debug plugin.
  --enable-plugin-cal     Enable calendar plugin. (required for any calendar
                          support)
  --enable-plugin-cal-evolution
                          Enable Evolution calendar plugin. Requires python
                          vobject
  --enable-plugin-lcdbiff Enable POP3 / IMAP email checker.
  --enable-plugin-sense   Enable Sense plugin. Requires pysensors
  --enable-plugin-lcdshot Enable LCDShot plugin. Take a picture of whatever is
                          on the LCD
  --enable-plugin-tweak   Enable Tweak plugin.
  --enable-plugin-tails   Enable Tails.
  --enable-plugin-display Enable Display (XRandR for resolutions and
                          rotation).
  --enable-plugin-voip    Enable Voip plugin. Integrate with Voip apps.
                          Requires backend plugin as well (e.g.
                          voip-teamspeak3)
  --enable-plugin-voip-teamspeak3
                          Enable Teamspeak3 plugin. Requires Voip plugin as
                          well
  --enable-plugin-trafficstats
                          Enable Traffic Stats plugin.
  --enable-plugin-impulse15
                          Enable Impulse15 plugin.
  --enable-plugin-pommodoro
                          Enable Pommodoro Timer plugin.
  --enable-plugin-game-nexuiz
                          Enable Nexuiz plugin.
  --enable-plugin-backlight
                          Enable Backlight plugin.
  --enable-plugin-notify-lcd2
                          Enable Notify LCD plugin. Takes over as notification
                          daemon and displays messages on LCD, blinks keyboard
  --enable-plugin-nm      Enable NM (Network Manager) plugin.
  --enable-plugin-lens    Enable Unity Lens plugin.
  --enable-plugin-webkit-browser
                          Enable Webkit browser plugin.
  --enable-plugin-things  Enable Things python animation API plugin.

Optional Packages:
  --with-PACKAGE[=ARG]    use PACKAGE [ARG=yes]
  --without-PACKAGE       do not use PACKAGE (same as --with-PACKAGE=no)
  --with-pic[=PKGS]       try to use only PIC/non-PIC objects [default=use
                          both]
  --with-aix-soname=aix|svr4|both
                          shared library versioning (aka "SONAME") variant to
                          provide on AIX, [default=aix].
  --with-gnu-ld           assume the C compiler uses GNU ld [default=no]
  --with-sysroot[=DIR]    Search for dependent libraries within DIR (or the
                          compiler's sysroot if not specified).

Some influential environment variables:
  CC          C compiler command
  CFLAGS      C compiler flags
  LDFLAGS     linker flags, e.g. -L<lib dir> if you have libraries in a
              nonstandard directory <lib dir>
  LIBS        libraries to pass to the linker, e.g. -l<library>
  CPPFLAGS    (Objective) C/C++ preprocessor flags, e.g. -I<include dir> if
              you have headers in a nonstandard directory <include dir>
  LT_SYS_LIBRARY_PATH
              User-defined run-time library search path.
  CPP         C preprocessor
  PYTHON      the Python interpreter
  PYTHON_VERSION
              The installed Python version to use, for example '2.3'. This
              string will be appended to the Python interpreter canonical
              name.
  PKG_CONFIG  path to pkg-config utility
  PKG_CONFIG_PATH
              directories to add to pkg-config's search path
  PKG_CONFIG_LIBDIR
              path overriding pkg-config's built-in search path
  PYGOBJECT_CFLAGS
              C compiler flags for PYGOBJECT, overriding pkg-config
  PYGOBJECT_LIBS
              linker flags for PYGOBJECT, overriding pkg-config
  FFTW_CFLAGS C compiler flags for FFTW, overriding pkg-config
  FFTW_LIBS   linker flags for FFTW, overriding pkg-config
  PULSE_CFLAGS
              C compiler flags for PULSE, overriding pkg-config
  PULSE_LIBS  linker flags for PULSE, overriding pkg-config
  ENABLED_LOCALES
              List of locales to enable
  FIXED_SIZE_FONT
              Font to use for fixed fonts. Defaults to Fixed
  UDEV_RULES_PATH
              Path for udev rules. Defaults to /lib/udev/rules.d
  DEVICEGROUP Group that the devices will be owned by. Defaults to plugdev
  DEVICEMODE  Permissions of the devices. Defaults to 0666

Use these variables to override the choices made by `configure' or to help
it to find libraries and programs with nonstandard names/locations.
```