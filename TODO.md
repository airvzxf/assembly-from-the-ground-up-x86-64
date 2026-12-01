# TO-DO's


## Programming from the ground up


### Me

#### Technical

- [x] Generate my theme of GNU Assembler and apply to the fenced code blocks. [Pandoc: Syntax highlighting](https://pandoc.org/MANUAL.html#syntax-highlighting).
- [x] Fix the missing include files with the source code.
- [x] Reduce the text columns for every assembly source file which is broken in the ePUB version, the limit is 55 characters.
- [x] Upgrade all the code blocks of Bash. Assemble with 32-bit and link the i386 emulation.
- [x] Rename the assembly source files with the prefix chapters and appendixes `001-`, `012`, `AA-` and `AF-`.
- [x] Execute and fix all the assembly source files.
- [x] Create bash script to compile and link all the assembler files.
- [x] Add line numeration to the included source files and the small pieces of code.
- [x] Removed the folder repository "airvzxf/assembly/linux/gas/programmingGroundUp", add a README to reference to this project.
- [x] Fix the cover and pages for PDF and ePUB also fixed the error in the HTML5 version.
- [x] Add page breaks for PDF.
- [x] Create a ToC (Table of contents).
- [x] Complete all my peronsal To-Do's which are hardcoded in the book.
- [x] Added the documentation changes in the Appendix G.
- [x] Add my own page in the book talking about the project and refer the GitHub Repository link.
- [x] Create releases as `./releases/v2020.12.01/ProgrammingGroundUp.epub`.
- [x] Release: create commands in the `./make.sh` script to replace the date (`date: 2020-12-10`) in the `book.md`.
- [x] Automate the release process with GitHub Actions.
- [x] Rename the modified book to _Assembly from the Ground Up: x86 32-bit Edition_, as the GFDL requires, and the repository to `assembly-from-the-ground-up-x86-32`.
- [x] Build the book with Quarto: one page per chapter with search, PDF (Typst) and ePUB.
- [x] Write the x86-64 edition: every chapter, appendix and example for 64-bit Linux (see `PORTING.md`).
- [x] Publish the website with Cloudflare Pages connected to this repository: <https://asm32.rovisoft.net/>.
- [x] Create the x86-64 edition in its own repository.
- [x] Port the text, the examples and the solutions to x86-64 (AT&T syntax, `syscall`, System V AMD64 calling convention).
- [x] Publish the website with the Cloudflare Pages project `assembly-from-the-ground-up-x86-64`: <https://asm64.rovisoft.net/>.

#### Knowledge

- [x] Add appendix for the solutions in every chapter (Appendix K).
  - [x] Chapter 2. Data Accessing Methods
  - [x] Chapter 3. Your First Programs
  - [x] Chapter 4. All About Functions Dealing with Complexity
  - [x] Chapter 5. Dealing with Files
  - [x] Chapter 6. Reading and Writing Simple Records
  - [x] Chapter 7. Developing Robust Programs
  - [x] Chapter 8. Sharing Functions with Code Libraries
  - [x] Chapter 9. Intermediate Memory Topics How a Computer Views Memory
  - [x] Chapter 10. Counting Like a Computer Counting
  - [x] Chapter 11. High-Level Languages
  - [x] Chapter 12. Optimization
  - [x] Chapter 13. Moving On from Here (no review questions)
- [x] Fix the spelling mistakes reported by [codespell](https://github.com/codespell-project/codespell).
- [x] Check grammar for all the book with [LanguageTool](https://languagetool.org/): clear mistakes fixed; style suggestions (such as "all of the" or commas in compound sentences) left as the original author wrote them.


### Author notes.

- [x] General.
  - [x] Dominique suggests I have an appendix of registers. Maybe in the Instructions appendix?
    - Added Appendix L. Registers and Flags; Appendix B and Chapter 3 point to it.
  - [x] Need to find places that need more filling out.  Reviews, definitely.
    - New review questions on the x86-64 material (Chapters 2, 3, 5, 6, 7, 9 and 11), answered in Appendix K; the new appendices L to O fill out the rest.
  - [x] Go back through and make sure that registers and memory are both fully described and fully distinguished.
    - Added "Registers and Memory" to Chapter 2: a comparison table, its consequences and a review question.
  - [x] Instructions needs some more beef from reference books.
    - Appendix B now also has `bswap`, `cltq`, `set`*cc*, `xadd`, `cmpxchg`, `lock`, the bit tests and scans, `leave`, the string instructions and a table of other instructions, from the Intel manuals; each one was run in the container.
  - [x] Appendices.
    - [x] A full description of the calling sequence for UNIX.
      - Appendix M. The System V Calling Sequence.
    - [x] A complete examination of the fetch-execute cycle.
      - Appendix N. The Fetch-Execute Cycle.
    - [x] A complete listing of registers and flags.
      - Appendix L.

- [x] Chapters.
  - [x] Chapter 2. Data Accessing Methods.
    - [x] This would be a good section for diagrams.
      - Added a text diagram for each addressing mode.
  - [x] Chapter 3. Your First Programs.
    - [x] Dominique suggests an extended example of this: Anything strange your program does and why it does it.
      - Added "When a Program Does Something Strange": four changes to the first two programs, run, with their real results explained.
  - [x] Chapter 4. All About Functions Dealing with Complexity
    - [x] Dominique says "This part can be confusing until one gets to the sample illustration code and then it makes sense."
      - The calling-convention section now starts with the whole call (caller, prologue, epilogue) in one listing, and "The Rule" box was rewritten.
  - [x] Chapter 5. Dealing with Files
    - [x] Do I need to introduce flowcharting or reference it here?
      - No: the book plans programs with lists of steps (Chapter 3, "Planning the Program"), which is enough for programs of this size.
    - [x] Needs to be re-sectionalized and reviewed
      - The explanation of `005-01-toupper` is now its own section, "How the Program Works", with four subsections.
    - [x] Probably need to start with a "hello world" program
      - The chapter now starts with `005-00-hello-world`, which writes to `STDOUT` with the `write` system call.
  - [x] Chapter 6. Reading and Writing Simple Records
    - [x] Need to add info on how to use a hexdump to read the values
      - Added the section "Looking at the Bytes of a File" (`hexdump -C test.dat`) and a review question.
  - [x] Chapter 10. Counting Like a Computer Counting
    - [x] These need to be converted to tables.
      - In this new format, I'm replacing the table images with ASCII tables, this format is fine.
    - [x] Need floating point reference. For more information on using floating point numbers in assembly language, `see:`.
      - Added references.
  - [x] Chapter 12. Optimization
    - [x] Dominique suggestion - have an appendix with multiple versions of optimized code
      - Appendix O: four versions of `strlen`, tested with Python and timed against the C library.


### My notes.

- [x] Chapters.
  - [x] Chapter 3. Your First Programs.
    - [x] Convert the "Layout of the 32-bit registers" image to a text format.
    - [x] Refer the GDB debug in the review sections for chapter 3.
  - [x] Chapter 4.All About Functions Dealing with Complexity
    - [x] Create a better example about the Stack software and hardware.
      - Referred to the chapter 9, section: Table of the Physical Memory in the program.
  - [x] Chapter 5. Dealing with Files
    - [x] Check if the values of the stack (%esp), 4(%esp), 8(%esp) are correct.
      - Yes, that's right.
  - [x] Chapter 8. Sharing Functions with Code Libraries
    - [x] Added output from the above command.
    - [x] Test this ldd section, what is the real result?
  - [x] Chapter 9. Intermediate Memory Topics How a Computer Views Memory
    - [x] Convert the image into the text table.
  - [x] Appendix F. Using the GDB Debugger.
    - [x] Add the plus signal to the GStabs: `as --gstabs` vs `as --gstabs+`.
    - [x] Looks like this is not a good example for the command `next` vs `step` and `until`.


### Pending in the official website.

- [x] Apply the bugs reported in the official resource page: [https://savannah.nongnu.org/bugs/?group=pgubook](https://savannah.nongnu.org/bugs/?group=pgubook).
  Reviewed all 49 bugs (2004–2022) against the x86-64 edition.
  - Fixed now: #47254 (introduction typo), #103640 support item and
    #24796 (Chapter 2: general-purpose registers; immediate, direct and
    indirect addressing told apart), #11930 (an omitted multiplier is 1)
    and #22205 (to/from/by) in Chapter 3, #10859 and #12272 (the
    `end_convert_loop` label is used) in Chapter 5.
  - Already fixed earlier or by the x86-64 rewrite: #8286, #8287, #8787,
    #10021, #10028, #10033, #10826, #10860, #10878, #10883, #10885,
    #11159, #11204, #11593, #13402, #14321, #14396, #15331, #15658,
    #16993, #17654, #17655, #17893, #18506, #19918, #21570, #22256,
    #23077, #24773, #24791, #25371, #26230, #32775, #37426, #37651,
    #40658, #48806, #52205, #59369, #62140, #12042 (Appendix L).
  - Don't apply: #10884 (the code font, DejaVu Sans Mono, tells `l` and
    `1` apart), #34698 (old GPG signatures; releases are on GitHub now),
    #10418 (a 2004 wish list: the C library is Chapter 8 and other
    architectures are Appendix P; Windows, BSD and inline assembly are
    out of scope).
- [x] Apply the support requests in the official resource page: [https://savannah.nongnu.org/support/?group=pgubook](https://savannah.nongnu.org/support/?group=pgubook).
  Reviewed all 11 support requests.
  - Done: #103641 (the sources are in resource.zip), #104537 (Chapter 9
    uses `brk` and `mmap`), #106602 (the programs are 64-bit and run on
    current Linux), #103640 (see the bugs above), #107109 (Chapter 3
    uses one label name).
  - Answered by the book: #105971 (`movl` with the letter l; the code
    font tells them apart), #106257 (the `heynow.txt` exercise has a
    solution in Appendix K).
  - Don't apply: #103023 (the old Savannah download page), #103642 (an
    A4 PDF; the book builds in US Letter only), #108564 (Texinfo; the
    book is built with Quarto into HTML, PDF and ePUB).
