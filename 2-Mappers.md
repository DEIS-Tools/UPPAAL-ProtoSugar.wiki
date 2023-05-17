This section lists and briefly describes all mappers currently implemented in ProtoSugar. Sections "_2.X_" gives more in-depth descriptions of each mapper and its features. These sections structured as "_2.X [CodeName]: [FullName]_". As mentioned in Section [1.2 Installation and configuration](https://github.com/DEIS-Tools/UPPAAL-ProtoSugar/wiki/1-Usage#12-installation-and-configuration), the "_CodeName_" is used to activate the mapper when launching ProtoSugar.

On this wiki, "_native [...]_" will refer to how the syntax or semantics in normal UPPAAL works. For example: the native query quantifiers `A[]`, `E<>`, etc.; or, the native channel type: `chan`.

- **TxQuan: Textual Quantifiers**
  - Adds textual variants of query quantifiers, which could help new users better understand what these mean.
  - E.g.: `A[]` can be `ALWAYS`, `E<>` can be `POSSIBLY`, and `-->` can be `LEADSTO`.
- **AutoArr: Auto Arrays**
  - Allows using lambda expressions (with dimension-indicies as parameters) to instantiate all locations in an array.
  - This is especially useful for instantiating arrays that follow a certain pattern or are simply very large.
- **PaCha: Parameterized Channels**
  - Allows passing values over channels from sender to receiver during synchronization.
  - Channels can have parameters, `chan(bool, int) ch`, where the sender will supply values, `ch(true, expression)!`, and the listener stores these values in variables `ch(bool_var, int_var)?`.
- **SeComp: Sequential Composition**
  - Allows a single location to reference an entire template, such that the "referencing" and "referenced" templates are (effectively) combined into one.
  - Sub-templates have "entry" and "exit" locations (instead of an init-location) and can be merged into another sub-template or a normal template.
- **(WIP) AioComp: All-in-One Composition** _(requires custom UPPAAL distibution)_
  - Adds sequential- and parallel-composition, where parallel components have the same structure as a UPPAAL model, but parameterized.
    - The syntax and semantics for sequential have been changed compared to SeComp. Whereas SeComp merges two templates on locations (cut-on-location), AioComp merges two templates on edges (cut-on-edge). Thus, two edges become one instead of two locations becoming one.
    - Also, AioComp merges sub-templates into their parent templates, whereas the old SeComp extension creates separate processes and synchronizes them. The approach in AioComp is more powerful and efficient.
  - Adds support for hierarchically declared "parallel components", "templates", and "sub-templates". Thus, a template declared under a parallel component can only be instantiated within an instance of that parallel component.