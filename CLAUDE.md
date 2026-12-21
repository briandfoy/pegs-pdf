# PeGS::PDF

A Perl module that draws Perl Graphical Structures (PeGS), the box and
arrow diagrams of scalars, arrays, hashes and references. It was used to
make diagrams for *Effective Perl Programming*. It is a subclass of
PDF::EasyPDF.

This file is for working in the repo. It isn't distributed;
`MANIFEST.SKIP` excludes it.

## Layout

* `lib/PeGS/PDF.pm` is the whole module. `$VERSION` lives here. The small
  `XYPoint` class is in a `BEGIN` block at the end of the same file.
* `Makefile.PL` is a modulino. Run it to build, or `require` it and call
  `arguments` to get the `WriteMakefile` data.
* `t/` holds the tests. `t/test_manifest` (Test::Manifest) sets which
  tests `make test` runs, so a new test file must be added there.
* `xt/` holds author tests.
* `examples/` has scripts that each write a PDF file. Check where a script
  writes before you run it.
* `MANIFEST` lists the files in the distribution. Add new files to it.
* The GitHub workflows come from https://github.com/briandfoy/github_workflows.

## Perl and prerequisites

* The minimum Perl is v5.36 (`MIN_PERL_VERSION` in `Makefile.PL`,
  `use v5.36` in the module).
* PDF::EasyPDF must be installed, even to compile the module.

## Tests

* `prove -l t` runs every file in `t/`. `perl Makefile.PL` and `make test`
  run only the ones in `t/test_manifest`.
* PDF::EasyPDF collects the drawing commands in `$pdf->{stream}` and
  writes the file in `close`. A test can check the stream without writing
  a file.

## How it works

* Positions are in points, from the bottom left of the page.
* The size methods at the top of the module (`font_height`,
  `padding_factor` and so on) are methods so a subclass can override them.
* `$pdf->{refs}` remembers where each array was drawn, so a second
  reference to it gets an arrow to the first drawing.
* `Makefile.PL` overrides `ExtUtils::MM_Any::libscan` on purpose, to stop
  the warning about `README.pod`. `INSTALL.SKIP` keeps that file from
  being installed.

## Git

* Claude may commit to git in this repo when a person asks it to.
