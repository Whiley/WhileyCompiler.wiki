Notes about a C code generator module for Whiley.

# Issues:
* type representations
* memory/heap management (garbage collection)
* native linkage
* 

# Design decisions
## Memory management
* objects will be boxed (UFN - until further notice)
* reference counts
* COW (copy on write)

# Details
## [structure] (https://github.com/DavePearce/Whiley/wiki/CCgenStructure)