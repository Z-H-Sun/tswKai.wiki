Wanna run the code yourself? Sure! Benefits are obvious, and it can be simple!

The next section will offer a simple and quick guide.

## Playground Mode Executable

Using this method, you can try out the up-to-date functions of the alpha version of tswKai3 and modify its source codes without the need of installing Ruby to your computer!

* A minimally Ruby-integrated executable `tswKai3_rt.exe`, which has been optimized for running tswKai3 (i.e., [issues here](2.1-‐-Running-in-Ruby-Runtime#caveats) have been taken care of), is provided and can be <ins>[downloaded here](../releases/download/v3.1.8/tswKai3_rt.exe)</ins>.

* Download <ins>[the latest source code](../archive/refs/heads/main.zip)</ins> (or source codes of any releases or branches *that are no earlier than v3.1*) and unzip.

* Place the executable obtained in the first step, `tswKai3_rt.exe`, in the root path of the tswKai3 source code repository.

* Run `tswKai3_rt.exe`. That's it!

  * In order to use the BGM enhancement function, you will need to download and extract the <ins>[MP3 package](../../tswBGM/raw/main/BGM.zip)</ins> to the root path of the tswKai3 source code repository. 
  * To [statically patch](1.2.1-‐-Patch-Config#features) a TSW executable, simply drag-drop it onto `tswKai3_rt.exe`.

---

A closer look at the playground-mode executable:

* It is actually a Ruby interpreter and runs the Ruby script file `main.rbw` in the same path, if present. Therefore, you can change the Ruby source codes of tswKai3 on the fly, and the changes made will be immediately reflected in your next run of `tswKai3_rt.exe`.

* You can also run other `.rb` or `.rbw` Ruby script files by drag-and-drop onto `tswKai3_rt.exe`. In these cases, `tswKai3_rt.exe` serves a similar purpose as `ruby.exe`.

  * For example, you can drag-and-drop `tswRev.rb` onto `tswKai3_rt.exe` to customize the corrections for TSW executables (see [Chapter 2.1](2.1-‐-Running-in-Ruby-Runtime#customized-corrections-of-tsw)).
  * `tswKai3_rt.exe` is a GUI program. Nevertheless, if the Ruby script calls `p`, `print`, and `puts` functions, a console window will be shown, and the texts will be printed out in the console window, unless the standard output has been redirected.

* To compile this playground-mode executable by yourself, please refer to [Chapter 2.3](2.3-‐-Compiling-from-Scratch).

## Next Steps

* If you feel it unsafe to use the executable that I provide...
* If you want to make changes to the code, e.g., adding more functions... (Please do fork my project and then submit a pull request!)
* If you want to know how to publish your own Ruby codes as a standalone executable...

Then read the following wiki pages:
* [Running in Ruby Runtime](2.1-‐-Running-in-Ruby-Runtime)
* [Publishing using Precompiled Exerb Header](2.2-‐-Publishing-using-Precompiled-Exerb-Header)
* [Compiling from Scratch](2.3-‐-Compiling-from-Scratch)
* [Updating Ruby Codes in the Compiled Executable](2.4-‐-Updating-Ruby-Codes-in-the-Compiled-Executable)

## Repository Structure

<details><summary>Click here for more details...</summary>

* **.gitattributes**,<br/>**.gitignore**,<br/>**LICENSE**, and<br/>**README.md**:<br/>
  Basic files, related to repository settings, license, and information, etc.
* **1.ico**,<br/>**ruby.ico**, and<br/>**tswKai3.exe.MANIFEST**:<br/>
  Icon files for `tswKai3.exe` and `tswKai3_rt.exe`, respectively; and the manefest file for both executables. These resource files will be included when compiling these executables; see [Chapter 2.3](2.3-‐-Compiling-from-Scratch).
* **tswKai3.exy**:<br/>
  The .exy YAML recipe file for generating a `tswKai3.exe` using a precompiled `exerb` header; see [Chapter 2.2](2.2-‐-Publishing-using-Precompiled-Exerb-Header).
* **tsw.patch.zip**:<br/>
  TSW patch files to replace the originally installed TSW files, useful only if you choose to install TSW and patch it manually; see [Chapter 1.1](1.1-‐-Run-TSW-Game#install-and-patch-manually-deprecated).
* **main.rbw**,<br/>**common.rb**,<br/>**strings.rb**,<br/>**stringsGBK.rb**,<br/>**gui.rb**,<br/>**tswMod.rb**,<br/>**tswModStatic.rb**,<br/>**tswMP.rb**,<br/>**connectivity.rb**,<br/>**monsters.rb**,<br/>**tswSL.rb**,<br/>**tswBGM.rb**,<br/>**tswKai.rb**, and<br/>**console.rb**:<br/>
  Ruby source files for the `tswKai3` app. `main.rbw` is the startup script. If you run `tswKai3` using the Ruby source codes (see [above](#playground-mode-executable) or [Chapter 2.1](2.1-‐-Running-in-Ruby-Runtime)), these files are required. For better understanding of their functionalities, please refer to the comments in each file, where the usage of most modules and methods have been well-documented.
* **tswKai3Option.txt**:<br/>
  Example configuration file for the advanced settings of `tswKai3`. The file follows Ruby syntax and will be loaded (executed) by `tswKai3` every time a new TSW game process starts and gets detected; see [Chapter 1.2](1.2-‐-Run-tswKai3#advanced-options).
* **tswRev.rb**:<br/>
  Statically apply essential patches and other corrections to the TSW executables; see [Chapter 2.1](2.1-‐-Running-in-Ruby-Runtime#customized-corrections-of-tsw).<br/>
  Note that this file is not part of the source codes for `tswKai3`, but rather a standalone Ruby script that can be run by opening it with `ruby.exe` (or by dragging the file and dropping it onto `tswKai3_rt.exe`, as described [above](#playground-mode-executable)).
* **tswSL.asm**,<br/>**tswBGM.asm**,<br/>**tswMod.asm**, and<br/>**tswRev.asm**:<br/>
  These files contain assembly codes used in the `tswSL`, `tswBGM`, and `tswMod` modules of `tswKai3`; and in `tswRev.rb`. Note that these file only serve to explain how the bytecodes in `tswSL.rb`, `tswBGM.rb`, and `tswMod.rb` work; they are not part of the source codes for `tswKai3`, and modifying or removing their contents will not have any effect to the functions of `tswKai3`.
* **vendor/win32** folder:
  * **api.c**:<br/>
    C source code for the `win32/api` Ruby library, forked from [cosmo0920/win32-api](https://github.com/cosmo0920/win32-api). The modifications to the file have been revealed at the beginning of the file; see the second caveat in [Chapter 2.1](2.1-‐-Running-in-Ruby-Runtime#caveats).
  * **compile.rb**:<br/>
    Compilation tool for the `win32/api` Ruby library; see the second point in the Solutions section in [Chapter 2.1](2.1-‐-Running-in-Ruby-Runtime#solutions).
* **compile** folder:<br/>
  This folder contains compilation tools for the `tswKai3` app.
  * **manifest.rb**:<br/>
    Used to read or write the manifest resource in the designated executable file. It can be used to solve the first caveat in [Chapter 2.1](2.1-‐-Running-in-Ruby-Runtime#caveats); see the first point of the Solutions section there. It can also be used to incorporate `tswKai3.exe.MANIFEST` into an `exerb`-packed `tswKai3.exe`; see [Chapter 2.2](2.2-‐-Publishing-using-Precompiled-Exerb-Header#run).
  * **mkexa.rb**:<br/>
    Used to generate the Ruby script archive for `exerb`. It is used when compiling `tswKai3.exe`; see [Chapter 2.3](2.3-‐-Compiling-from-Scratch). It can also be used to update the Ruby codes in an already compiled `tswKai3.exe`; see [Chapter 2.4](2.4-‐-Updating-Ruby-Codes-in-the-Compiled-Executable#additional-notes).
  * **updateExe.rb**:<br/>
    Used to update the Ruby codes, version information, and other resources for an already compiled `tswKai3.exe`; see [Chapter 2.4](2.4-‐-Updating-Ruby-Codes-in-the-Compiled-Executable).
  * **rakefile.rb**:<br/>
    Used to compile `tswKai3.exe` and `tswKai3_rt.exe`; see [Chapter 2.3](2.3-‐-Compiling-from-Scratch#run).
  * **ruby_configure.sh**:<br/>
    Used in `rakefile.rb` when compiling Ruby 1.8.7 static library.
  * **config.h**,<br/>**resource.h**, and<br/>**resource.rc**:<br/>
    Header and resource files for the compilation of `tswKai3.exe` and `tswKai3_rt.exe`.
* **tswLauncher** folder:<br/>
  This folder contains the C source code for `tswLauncher`; see [Chapter 1.1](1.1-‐-Run-TSW-Game#tswlauncher-functions). 
  * **README.txt**:<br/>
    Explains the basic functionality of `tswLauncher` and how to compile it. 
  * **101.ico**,<br/>**102.ico**,<br/>**103.ico**,<br/>**104.ico**,<br/>**2.ico**, and<br/>**2.manifest**<br/>
    Icon files and the manefest file for `tswLauncher.exe`. The first four icon files are for the main dialog buttons. These resource files will be included when compiling the executable.
  * **msg.mcp** and<br/>**res.rc**<br/>
    Resource files for `tswLauncher.exe`. `msg.mcp`, which contains warning and error strings, will first be preprocessed by `cpp` to expand the macros therein and then compiled by `windmc` into a message table resource file. `res.rc`, which contain version information, dialog layout, and string tables, will be compiled by `windres` into a binary object file.
  * **gui.c**,<br/>**gui.h**,<br/>**msg.h**,<br/>**patch.c**,<br/>**patch.h**,<br/>**tswLauncher.c**, and<br/>**tswLauncher.h**<br/>
    C source files for the `tswLauncher` app. For better understanding of their functionalities, please refer to the comments in each file, where the usage of most methods have been well-documented.
  * **compile.bat**:<br/>
    Compilation tool for the `tswLauncher` app. You must use a 32-bit C compiler toolchain. If multiple C compilers are present in the `PATH`, you may want to specify `CC` and `CDIR` environment variables to use the desired C compiler toolchain. See `README.txt` for more information.

</details>