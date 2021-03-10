Modules define libraries or executables. A module source is under the `src` folder in the execution path of the compiler or the specified by the llama.module file in the execution path.

## Basic llama.module structure
```
src_folder: './MyAppSrc'
module_name: 'MyAppModule'
export_module_info: true
type: exe | dlib | lib
```
For more information see [Tool chain](Tool-chain)
## Example
Given the folder MyAppFolder with the following structure:
- MyAppFolder
  - llama_module.config
  - src

If llama.module is found it will use the config file.  
Given the above config file and:  
`> MyAppFolder: $ LlamaLang compile .`   

The compiler will search for source files under the './MyAppSrc' folder and match the directive `#module "MyAppModule"`.  
Else it will search for source files under the src folder and match the directive `#module "MyAppFolder"`:  

