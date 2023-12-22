# Background
The atomic simulation environment is a highly practical package that allows researchers to setup calculations using different software but in a reproducible way. It allows one to piece together lower level commands to output calculations of more or less arbitrary complexity. 

Though this is certainly powerful, it comes at the expense of having to create system specific scripts/programs for the most part. Even when programs are more general and can be used elsewhere, the user might find him- or herself in a position of creating a vast amounts of copies of said script placed in different directories.

The purpose of this package was to offer a high-level syntax for running many types of evaluations using the same package, installed in one place. The result is a command line interface (CLI) for running single-point energy/force calculations, energy minimisation, equation of state and also molecular dynamics simulations using a single command and some input parameters specified in a file.

# Details
## Script structure
The package is modular so as to allow others to expand it with new modes as a need arises. The general structure is that the software is itself run in `__main__.py`. For a given mode, the main function initiates mode specific objects that parses all inputs using a common configure class. All mode classes must be children of this class and also placed in separate files. This reduces clutter and makes the code more understandable, which is especially important when going with the object oriented approach. Further, each mode class must contain a run()-method to work with the main function. From the code snippet below it becomes immediately clear that this makes it possible to add additional modes by simply creating a new mode file (containing a mode class) and then adding another if statement related to it in the `__main__.py` script.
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

## Code specific
One of the features of this package is that all inputs is parsed using the same class (`Configure()` in `configure.py`). This package is also able to go through multiple structures that have been specified in the same input. The class looks something like
```
class Configure(object):
    def __init__(self,
            mode_params,
            global_params,
            input_structure,
            output_structure
        ):
        self.mode_params = mode_params
        self.global_params = global_params
        self.input_structure = input_structure
        self.output_structure = output_structure
        
        ...

        # Some code that results in
        self.atoms = #List of atoms objects read from .xyz, .pdb or .traj file

        # Methods
        ...
```
where the most important part is the fact that `self.atoms` is inherited to all other classes when they are initialised with `Configure` as an argument. These classes should be decorated with methods that prepares the atoms objects for being run through as evaluation of some kind. As an example, different ensembles are initialised by different classes. The main function then includes e.g.
```
    if mode in ensemble_methods.keys():
        setup = md.MolecularDynamics(...)
        if mode = 'NVT':
            # Initiates a mode object
            setup.nvt()
    
    setup.run()
```
where `MolecularDyamics` includes the class method `nvt` that initialises a `dyn=Langevin(...)` so that a the `run` method can iterate over all `dyn` objects that pertains to an element in `self.atoms`. 

The point here is that each mode should be prepared to, in some way depending on the type of mode (e.g. single-point, MD etc), be able to iterate over all atoms objects that have been read during initialisation. Naturally, then , the `run()` method then iterates over all structures. Then, `ase.io.write('filename.extension', self.atoms)` will save all reevaluated structures of the input into a new output file.

## Errors
To aid the user in tracking down errors when the package is not running as it should, it is important to write code that produces error messages. To make this more simple, the `Configure` class includes a method called ´error_msg` which will simply print each of its arugments one line after the other.

Consider the following example. Since ASE relies on `Calculator` classes that have been developed by other parties, writing a CLI or arbitrary calcualtors is non trivial. The solution (within this package) to this is to let the user specify a script that includes all necessary definitions and `asemd` will simply import that part of the code into it own. If the file is not read- or its contents not processed correctly, the user should be made aware of it. To this end, frequent use of `try/except` in conjunction with `error_msg` can be seen throughout the code. For example,
```
try:
    a.calc = self.acquire_calc(self.calculator)
except:
    self.error_msg(
        'CRITICAL ERROR',
        'Missing calculator!',
        'Select EMT (for testing) or specify a python script that contains all calculator\ndefinitions by including:',
        'Global/MODE:\n  calculator: EMT/name_of_script',
        'in the YAML input file.'
    )
    sys.exit()
```
will attempt to load the calculator from a script but will print the error and then exit the program if unsuccessful.

Two main types of error exist---critical and warnings. The former should result in the code aborting and must therefore always be used in cases where the programmer knows nothing will come of it. Warnings should be printed without aborting and are reserved for cases where an output can be produced but at the risk of some problems. If a log file exist, for example, and the user runs two modes simultaneously, the contents of the log file will not be ordered as two runs will append to it at the same time, a warning is issued. This is not considered critical as log files are not the most important output and the user might not even run multiple instances at a time.