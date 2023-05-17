# UPPAAL ProtoSugar
UPPAAL ProtoSugar – short for "_**Proto**typer for Syntactic **Sugar**_" – allows for quick and cheap prototyping of new language features by means of mapping/rewriting models, thus circumventing the need to spend many hours implementing the full feature in the UPPAAL engine before being able to test it in a practical setting. 

ProtoSugar is a "middleware" that is integrated between the UPPAAL GUI and the UPPAAL engine where it intercepts and rewrites certain commands/responses going between the GUI and engine. The image below shows a simplified overview of ProtoSugar's integration and functionality, where some things are simplified and some are left out.

![ProtoSugarOverview](https://github.com/DEIS-Tools/UPPAAL-ProtoSugar/assets/37299188/408f58a4-ee5f-4ff2-b129-d79da5ba2475)

The above image depicts how an input model or query is intercepted by ProtoSugar and mapped. If the mapping succeeds, the result is sent to the engine, otherwise, errors are returned to the GUI. Next, the engine either returns a successful result or a list of errors, which are put through the mapping in "reverse order" to "back-map" them onto their "correct locations" in the original model (since the results and errors are generated based on the mapped model).

**Wiki contents:**
- "[1 Usage](https://github.com/DEIS-Tools/UPPAAL-ProtoSugar/wiki/1-Usage)": Describes how to download, install, and configure ProtoSugar.
- "[2 Extensions](https://github.com/DEIS-Tools/UPPAAL-ProtoSugar/wiki/2-Extensions)": Shortly describes the mappers/extensions added by ProtoSugar.
  - Sections "2.X" describe mappers/extensions in more detail.
- "[3 Framework structure](https://github.com/DEIS-Tools/UPPAAL-ProtoSugar/wiki/3-Framework-structure)": Describes the code-structure of the ProtoSugar framework and how to add new mappers/extensions.