# Notes:


### Abstract

### Introduction
- **Scene Setting**
- **Motivation**
- **Contributions + Outline**

### Content
- **Background**
- **Content**

    - **Bindings**
        - **outline:** this
        - **intro:** bindings general overview and usage
        - **background:** 
            sn-bindgen vs existing bindings
            scala native specific information and limitations
            glew vs glad vs glfw vs glut etc, 
        - **content:** 
            how bindings were generated
            scala-sbt setup
            scrapping around
            linking was a pain in the ass
        - **conclusion:** 
            it would've saved loads of time to use out of box bindings but allows for direct control over the bindings and ensures peace of mind for 1-to-1 opengl bindings

            very slow to compile
            
            and fucking destroys metals

            mention again that opengl code is overly complex, now requires manipulation of scalanative pointers, etc.

    - **Domain Specific Language**
        - **outline:** this
        - **intro:** 
            DSL helps avoid user seeing implementation detail
            bindings are ugly 
            can abstract out all scalanative pointer stuff
        - **background:** 
            further on existing dsl comparisons
            existing ASTs 
            grammar types (EBNF)
        - **content:** 
            explain usage and decisions made - i.e., anchoring, primitives to support, etc.
            use of internal AST mesh and conversion required (why only triangles, etc.,)
        - **conclusion:** 
            interrogate design

    - **Rendering**
        - **outline:** this
        - **intro:** design of AST helps provide solid fundamentals for opengl rendering
        - **background:** any greater detail on opengl rendering
        - **content:** explain rendering of AST by runtime interpretation (NOT compilation)
        - **conclusion:** slow and wasteful - could be using optimising techniques!!

    - **Staging**
        - **intro:** this
        - **background:** further staging and metaprogramming background in relation to AST
        - **content:** explain one by one staging optimising techniques and work required to give a state that allows for optimisation
        - **conclusion:** cool

- **Related Work**
    - I do not know

### Conclusion
- **Summary**
- **Motivation**
- **Closing Remarks**