Binary format of web assembly is consumable by host (i.e. browsers)
=Reference=
==WriteModule()==
 function WriteModule(m: TWasmModule; dst: TStream): Boolean;
The function takes the WebAssembly module and writes the contents to the stream in binary format.
