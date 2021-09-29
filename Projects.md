A `behave` project can (and should) consist of many files:
1. The main file (required)
2. Several secondary files (highly recommended)

The file extension for `behave` files is `.beh`. You must follow this otherwise no secondary files will be detected or imported. 
Secondary files can be placed in nested folders or alongside the main file.

## Imports

Every file can contain `import`s. They are used to bring items (`struct`s, `enum`s, `template`s, and functions) from secondary files into scope so they can be referred to by `Item` instead of `This.Very.Long.Path.To.My.Item`.

Imports are handled at a file level, so they are only allowed at the top level. You don't have to put them at the top of each file, but since they apply throughout the file and not just the usages below them, it is a *very* good idea to put them all at the top.

An import statement is written:
```py
import Path.To.File.Or.Folder;
```
The path is relative to the main file, so `import This` would look for a file or a folder named `This` in the same folder as the main file.

It will then bring everything inside `This` into scope. If `This` is a file, all the items inside it will be brought into scope. If `This` is a folder, all files and subfolders inside it will be brought into scope.

## Main File

The main file of a `behave` project can contain two elements: `lods` and `behavior`. The `behavior` element is optional.

### `lods`

The `lods` element allows you to define the `.gltf` files to use as LODs in your model.

It is written:
```rs
lods {
    <min_size> -> <lod_file>,
    // Which would look something like:
    50 -> "LOD1.gltf",
    0 -> "LOD2.gltf"
}
```

Note that trailing commas are *not* allowed.

`min_size`: The minimum size of the *bounding sphere* of your object as a percentage of the size it takes on the screen. This is followed then the graphics setting `Object Level of Detail` is set to `100`. Other values will scale these values down as appropriate.

`lod_file`: The path to the `.gltf` file to use, relative to the directory where the output `.xml` is placed. This is checked at compile-time, and if the file does not exist, an error is raised.

### `behavior`

The `behavior` element defines how the model will `behave` (haha get it). It is optional as not all models require behaviors.

It is written:
```rs
behavior {
    <behavior_expressions_or_declarations>
}
```

The `behavior` element contains a list of [behavior expressions](https://github.com/Synaptic-Simulations/behave/wiki/Templates) or [variable declarations](https://github.com/Synaptic-Simulations/behave/wiki/Statements#Variables).

## Secondary Files

All the secondary files can contain a list of items:
1. [`struct`s](https://github.com/Synaptic-Simulations/behave/wiki/Types#Structs)
2. [`enum`s](https://github.com/Synaptic-Simulations/behave/wiki/Types#Enums)
3. [`template`s](https://github.com/Synaptic-Simulations/behave/wiki/Templates)
4. functions (`fn`)

Functions are declared much like in [here](https://github.com/Synaptic-Simulations/behave/wiki/Types#Functions), 
but since they are items you need to add an `<ident>` between the `fn` and argument list:
```rs
fn <ident>(<args>) -> <ret> {
    <code>
}
```