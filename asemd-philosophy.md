The atomic simulation environment is a highly practical package that allows researchers to setup calculations using different software but in a reproducible way. It allows one to piece together lower level commands to output calculations of more or less arbitrary complexity. 

Though this is certainly powerful, it comes at the expense of having to create system specific scripts/programs for the most part. Even when programs are more general and can be used elsewhere, the user might find him- or herself in a position of creating a vast amounts of copies of said script placed in different directories.

The purpose of this package was to offer a high-level syntax for running many types of evaluations using the same package, installed in one place. The result is a command line interface (CLI) for running single-point energy/force calculations, energy minimisation, equation of state and also molecular dynamics simulations using a single command and some input parameters specified in a file.

The package is modular so as to allow others to expand it with new modes as a need arises. The general structure is that the software is itself run in `__main__.py`. For a given mode, the main function initiates mode specific objects that parses all inputs using a common configure class. All mode classes must be children of this class and also placed in separate files. This reduces clutter and makes the code more understandable, which is especially important when going with the object oriented approach. Further, each mode class must contain a run()-method to work with the main function. From the code snippet below it becomes immediately clear that this makes it possible to add additional modes by simply creating a new mode file (containing a mode class) and then adding another if statement related to it in the `__main__.py` script.

The following example of the main function reveals why:
```
import asemd.some_mode as mde

def main():
    ...
    # mode is parsed from the terminal command
    mode = args.mode
    
    # Initiate variables ...

    if mode = 'SOME-MODE':
        # Initiates a mode object
        setup = mde.SomeMode(**variables)
    
    setup.run()
```