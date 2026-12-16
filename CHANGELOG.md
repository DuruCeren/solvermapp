# Changelog

All notable changes are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- **ODEs of any order, up to fifth:** `\frac{d^3x}{dt^3} = ...`, `\frac{d^n x}{dt^n}`, `\dddot{x}` and `\ddddot{x}`, alone or times a coefficient. A card of order n is integrated as a chain of n first-order equations, the way second-order ODEs already were.
  - The states are x, ẋ, ẍ, `\dddot{x}`, `\ddddot{x}` (code names `x`, `x_dot`, `x_ddot`, `x_dddot`, `x_ddddot`). Each needs a start value; their unit and description are filled in from x (m, m/s, m/s^2, ...).
  - On the right side, the lower derivatives are the states: `\frac{d^2x}{dt^2}` or `\ddot{x}` in a third-order ODE is ẍ.
  - The card, the code comments and the report say the order and name the states; the type badge shows *3rd order*, *4th order*, ...
  - Plain math: `d3x/dt3` (and any order up to 9 in the notation).
- Export test against exact solutions: x''' = -x, y'''' = -4y (written with dots), and a third-order equation with a coefficient and lower derivatives on the right side; Python, Fortran and the browser agree with the exact values to 3e-10.

### Changed

- The Values table of an ODE card lists its states first, in order (x, ẋ, ẍ), then the other inputs.
- Derivatives above fifth order are refused (*Not supported yet*); before, everything above second order was.

## [1.0.1] - 2026-12-16

### Fixed

- Equations in notation that is not solved yet are now refused instead of misread. They get the type **✕ Not supported yet**, the card says why and what to write instead, and they are left out of the plan, the dependency graph, the variables, the code, the report and the flowchart. The Plan, Code and Report tabs say which equations were left out. This covers:
  - partial derivatives (`\partial`) and `\nabla`;
  - derivatives above second order (`\frac{d^3x}{dt^3}`, `\dddot{x}`), and derivatives written with primes (`x'''`) or as `x^{(n)}`;
  - a derivative of an expression (`\frac{d}{dx}\left(k \frac{dT}{dx}\right)`);
  - a derivative on the right side, except `\frac{dx}{dt}` in a second-order ODE (the rate state);
  - a derivative on the left side that is not an ODE (`m \ddot{x} + c \dot{x} + k x = 0` written as a sum);
  - derivatives whose orders do not match (`\frac{d^2x}{dt^3}`).

  In 1.0.0 such equations could be read as ordinary equations, and their exported code was wrong. Saved projects are checked again when they are opened.
- The README's link to the app pointed to a placeholder address; it now opens the app.

### Added

- The app page describes itself to search engines and link previews (description, preview image, software metadata).
- The README opens with a short animation, from the equations to the code.

## [1.0.0] - 2026-10-28

First public release.

### Writing a model

- One card per equation, in plain math (`Re = rho*u*D/mu`) or LaTeX, with a live preview.
- The equation type follows from the notation, so there is no menu to set:
  - explicit;
  - marching loop (`y_{n+1}`) and convergence loop (`y_{new}`);
  - summation and integral (trapezoidal rule);
  - implicit (Newton-Raphson, or a direct solve when linear);
  - first- and second-order ODEs (RK4 or Euler);
  - function definitions (`\mu(T) = ...`).
- Outputs and inputs are found automatically, and can be edited.
- *Applies when* conditions turn equations for the same output into a switch.
- Vectors and matrices: bold symbols, dot, cross and element-wise products, transpose, inverse, norm; values entered in a grid.
- Index notation (`m_i`, `k_{ij}`, `\sum_{j \ne i}`, `\sum_{i<j}`): a model with N bodies or species is written once for any N.
- Unit check of every equation (SI dimensions, prefixes, `°C`).
- Implicit equations: a root plot with every root, and `guess`, `min` and `max` to choose the physical branch.

### What you get

- Plan: the dependency graph and the order of solution, with coupled blocks and ODE systems.
- Flowchart: SVG, PNG, TikZ (standalone `.tex`) and Mermaid.
- Code: Python, MATLAB and Fortran solvers, with ODE trajectories saved as CSV on request.
- Report: a LaTeX model description (variables table, equations with sources, algorithm, flowchart) and a BibTeX file.

### Working with the app

- Guide page and a first-visit tour.
- Built-in example: the N-body problem (three bodies on the figure-eight orbit) in index notation.
- Eight example projects.
- Equation list:
  - numbering by position;
  - drag to reorder or copy;
  - copy and paste between projects;
  - multi-selection and keyboard shortcuts;
  - collapsible.
- File menu: import and export projects and single cards.
- Work is kept in the browser automatically, and many actions can be undone.
- Light and dark theme.
- Math display keeps working without a connection, by showing the LaTeX source.

### Quality

- The app is split into plain scripts with no build step. It opens from disk or from GitHub Pages.
- Tests run in headless Chrome:
  - about 65 interaction checks;
  - an HTML-escaping check;
  - snapshots of the generated code, report and flowchart for every example;
  - an export test that runs the solvers in Python, gfortran and MATLAB against the browser and against exact references.

### Known limitations

- Not supported yet:
  - ODEs above second order;
  - partial differential equations;
  - boundary value problems;
  - stiff ODEs.
- Equations of these kinds are not refused yet: they can be misread, and their exported code is wrong. See [ROADMAP.md](ROADMAP.md).

[Unreleased]: https://github.com/DuruCeren/solvermapp/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/DuruCeren/solvermapp/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/DuruCeren/solvermapp/releases/tag/v1.0.0
