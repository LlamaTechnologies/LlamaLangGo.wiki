The philosophy of LlamaLlang is that the compiler does everything for you.  
You just need to specify a configuration file called `llama.build` and it will compile as you need.
```
arch: amd | arm | llvm
os: windows | linux | macos | android | ios
modules: "./src/llama.module", "./game/llama.module"
optimization: code_size | performance | both | none
config: DEBUG | DEBUG_INFO | RELEASE
enable_test_run: true | false
disable_reflection: true | false
disable_namespace_def: true | false
disable_methods: true | false
disable_lambdas: true | false
enforce_code_style: true | false
code_style: "./llama.codestyle"
custom_options: "./llama.options"
```

## Llama build options
in the file `llama.options` you set the options and a code snipet that is generated before compiling the program.
```
#descr "Directory of the dependencies' modules"
libs_directory : string;
#code
{
   libs_directory;
}
```