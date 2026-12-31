                              Desexonix

                 Sexonix image extractor by Popov Evgeniy Alekseyevich

                             Version 1.8.9

The program description.

This program lets you extract the images from the Sexonix game. It is stored in the Sexonix.pic file.
The extracted images will be saved in Microsoft Windows Bitmap format (256 colors with an indexed palette).
This program takes a target file name as the command-line argument.

The supported operating system list.

This program can be built under one of the following operating systems:

Unix-like system.
Haiku.
Microsoft Windows 2000 or higher.

License.

This program is distributed under the GNU GENERAL PUBLIC LICENSE (version 2 or later) terms.

Exit codes.

0: The operation was successfully completed.
1: The target file name is empty.
2: Can't open the input file.
3: Can't create the output file.
4: Can't close the output file correctly.
5: Can't get the file size!
6: Can't rewind the file!
7: Can't read data!
8: Can't write data!
9: The target file length is 0.
10: The target file length is invalid.
11: Can't allocate memory.
12: The command-line arguments are invalid!

Thanks.

Big thanks to the CTPAX-X team (http://www.ctpax-x.org) for inspiration.

The source code.

The code was compiled under Open Watcom.
You can compile it with any modern C compiler.
The source code can be compiled for a wide range of operating systems, but you need to create a makefile or a build script by yourself.
I provide only two things: the binary file for Windows and the makefile for Linux.

Install and uninstall under Linux.

Follow these steps:

1. Extract the content of the source code archive.
2. Open a terminal and go to the source code directory.
3.
Run as root to install: make install
Run as root to uninstall: make uninstall

Version history.

0.1: The initial version.
0.2: The target file size checking has been added.
0.3-0.4.2: The small changes.
0.4.3: A minor bug has been fixed.
0.4.4: The small changes.
0.4.5: A minor bug has been fixed.
0.4.6-0.5.3: The small changes.
0.5.3.1-0.5.3.2: The makefile has been updated.
0.5.4-0.5.9: The small changes.
0.6: The unused code has been removed.
0.6.1-0.6.2: The small changes.
0.6.3: Visual C++ support has been improved.
0.6.3.1-0.6.3.2: The documentation has been updated.
0.6.4: The small changes.
0.6.4.1-0.6.4.2: The documentation has been updated.
0.6.5: The source code was recompiled under Tiny C Compiler.
0.6.5.1: The makefile has been updated.
0.6.6: The small changes.
0.6.6.1: The documentation has been updated.
0.6.7: The small changes.
0.6.7.1-0.6.7.2: The documentation has been updated.
0.6.8-0.7.4: The small changes.
0.7.5: The file processing has been improved.
0.7.6: The small changes.
0.7.7: A minor bug has been fixed.
0.7.8: The small changes.
0.7.9-0.8: A minor bug has been fixed.
0.8.1: The small changes.
0.8.2-0.8.6: A minor bug has been fixed.
0.8.7-0.8.8: The small changes.
0.8.9: A minor bug has been fixed.
0.9: The small changes.
0.9.1: A minor bug has been fixed.
0.9.2: The small changes.
0.9.3: A minor bug has been fixed.
0.9.4-0.9.5: The small changes.
0.9.6: A minor bug has been fixed.
0.9.7: The small changes.
0.9.8: A minor bug has been fixed.
0.9.9: The small changes.
1.0-1.0.6: A minor bug has been fixed.
1.0.7: The small changes.
1.0.8-1.1: A minor bug has been fixed.
1.1.1: The small changes.
1.1.2-1.1.3: A minor bug has been fixed.
1.1.4: The small changes.
1.1.5-1.1.6: A minor bug has been fixed.
1.1.7: The small changes.
1.1.8: A minor bug has been fixed.
1.1.9-1.2.2: The small changes.
1.2.3: A minor bug has been fixed.
1.2.4-1.2.6: The small changes.
1.2.7-1.2.8: The file processing has been improved.
1.2.9-1.3.7: The small changes.
1.3.8: A minor bug has been fixed.
1.3.9: The file processing has been improved.
1.4-1.4.1: The small changes.
1.4.2: Microsoft Windows Bitmap format support has been added.
1.4.3: Truevision TGA format support has been removed.
1.4.4-1.4.6: Microsoft Windows Bitmap format support has been improved.
1.4.7: The memory usage has been reduced.
1.4.8: The small changes.
1.4.9: A minor bug has been fixed.
1.5-1.5.5: The small changes.
1.5.6-1.5.8: Microsoft Windows Bitmap format support has been improved.
1.5.9-1.7.4: The small changes.
1.7.5: The error handling has been improved.
1.7.6: The small changes.
1.7.6.1: The documentation has been updated.
1.7.7-1.7.8: The file processing has been improved.
1.7.9: The small changes.
1.8: The error handling has been improved.
1.8.1: A minor bug has been fixed.
1.8.2: The file processing has been improved.
1.8.3-1.8.5: A minor bug has been fixed.
1.8.6: The file processing has been improved.
1.8.7: The small changes.
1.8.8: The path processing has been improved.
1.8.9: The small changes.