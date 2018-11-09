# Building

This project depends on the following modules :

* menhir
* dune
* ANSITerminal
* dlist
* lwt
* lambda-term

You can install them by typing :

```bash
$$ opam install menhir dune ANSITerminal dlist lwt lambda-term
```
You can build the project by going to the root folder and using :
```bash
$$ make
```

In order to install the compiler, just type :
```bash
$$ make install
```

# Use the compiler

To use the compiler, you can just type :
```bash
$$ dlgcompile [input.dlg] [output.dlp]
```

The input file must be a .dlg file. The output file is a .dlp (dialog language p-code) file,

# Test your script

You can test your compiled script (the produced .dlp file) by using :

```bash
$$ dlgvm [script.dlp]
```
