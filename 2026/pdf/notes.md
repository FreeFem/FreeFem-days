- what new features do users need in FreeFEM
    - 'online' documentation a la PETSc + document underlying c++ objects
    - complete pass on error messages/asserts
    - need support for maintaining / distributing scripts from users
    - automatic differentiation
    - curved elements
    - High-order & faster BEM
    - FreeFem-CS (integrated development environment) / FF-JS (javascript web -> WebGL ?) A. Le Hyaric
    - maintain spack / docker / guix packages
    - rewrite 2D -> Generic ; here validation very important
    - rewrite DG ; high-order DG ? ; Hybrid DG ?
    - spectral elements TROP COMPLIQUE !! :(
    - double integrals (surface, volume) with a user-specified kernel
        - compilation : go from DSL definition of the kernel to C++ without overheads
    - rewrite tensors in varfs

- our vision going forward
    - AI assisted development, human reviews
    - keep control and understanding of the code base
    - scoped PRs 
    - AI review agents ?

- good practices:
    - tools to measure the level of complexity and dependencies of the code base
    - prompt to keep input, context, output sizes in check
    - can use IA to generate code adapted for specific purpose/hardware ponctually

- graphics : libraries / hardware evolve fast, hard to review if you don't know the techs

- validation :
    - for now we did not touch the kernel
    - software validation harder (reproducibility, ..) than checking maths proofs (lean)
    - more end-to-end tests, but inflates the code base

- AI vs calculator:
    - I still know how to do w/o a calculator ; I may lose skills relying on AI
    - as models evolve, less incentive to review / follow along / fix
        - friction between productivity/check/learn

- before PhD : learn without LLMs
- during PhD : learning vs productivity ?
    - pas encore assez de recul pour avoir un regard critique sur ce que dit un LLM
    - use AI to validate my proofs

- alternatives to Anthropic/OpenAI
    - what we can do with open models locally
    - you can still do a lot with small local open models: bugs hunting, ..

- fairness / environment / energy
    - cheap for how long ?? depending on AI a lot can be dangerous
    - some predictions are alarming
    - ATelier d'ÉCOlogie POLitique https://atecopol.hypotheses.org/12971
