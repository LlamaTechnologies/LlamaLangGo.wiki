Reflection information types are the one used to represent the information about the program.  
They are defined in the module "Reflection" and namespace "System".  
This is a list of all types used for reflection.
- [Variable](#Variable)
- Parameter (alias for [_Variable_](#Variable))
- [Type](#Type)
- [Function](#Function)
- [Method](#Method)
- [Namespace](#Namespace)
- [Module](#Module)

## Base information
All types used to represent reflection information (except for module) have these properties:
- namespace: Namespace

## Variable
Represents the information about a variable.
- name: string
- type: Type

## Type
Represents the information about a type, can be built-in types or custom types.  
- name: string
- size: uint64
- isCompundType: bool
- methods: []Method
- fields: []Variable

## Function
Represents the information about a function.  
- name: string
- content: Block
- parameters: []Parameter

## Method
Represents the information about a method.  
- name: string
- content: Block
- parameters: []Parameter
- parentType: Type

## Namespace
Represents the information about a namespace or a function/method content.
- name: string
- module: Module
- statements: []string
- functions: []Function
- types: []Types
- variables: []Variables

## Module
Represents the information about a program/library.
- namespaces: []Namespace
- functions: []Function
- variables: []Variable
- types: []Type
- entryPoint: Function