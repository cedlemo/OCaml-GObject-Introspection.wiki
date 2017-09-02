The Loader module is used to load a namespace and generate automatically most
of the Ctypes bindings. Here is the `samples/gi_builder_glib.ml` code :

```ocaml
module GI = GObject_introspection

let print_infos loader =
  let namespace = GI.Loader.get_namespace loader in
  let version = GI.Loader.get_version loader in
  print_endline (">> " ^ namespace);
  print_endline ("\t - version :" ^ version)

let () =
  match GI.Loader.load "GLib" () with
  | None -> print_endline "Please check the namespace, something is wrong"
  | Some loader -> print_infos loader;
    let loader = GI.Loader.set_build_path loader "samples" in
    GI.Loader.parse loader ()
```

It generates the GLib bindings (not all for now) in `samples/GLib/lib`

### Loader Implementation
The idea is to iterate through all the toplevel baseinfo of the namespace and
generate the related Ctypes bindings automatically. The loader use the `Bindings_builder`
module which relies on the `Bind_*` modules (Bind_structure for example).

### Loader Progress

#### Builders Started

  * Module constants
  * Structures
  * Unions
  * Enumerations
  * Flags (enumerations but handled as list).

#### Builders Next

  * Module functions

#### Builder Code rules

##### Module constants

There are 2 kinds of constants described by a `GIConstantInfo` (`Constant_info` module):
  * the ones that are directly in the main namespace.
  * the ones that are related to an object or an interface.

 The firsts, the module constants, are generated as value in the core.mli and core.ml
 files. They can be used with `GLib.Core.a_constant` for example.
 The seconds will be generated in the files of the object or of the interface.

##### Structures And Unions
  * For each a module is created in a mli file and a ml file.
  * For a C name `MyStructName`, the OCaml type is named `My_struct_name.t`
  * For a C name `MyStructName`, the Ctypes typ is named `My_struct_name.t_typ`
  * the fields are named `f_field_name` (in order to avoid conflict with OCaml keywords).

##### Enumerations

###### Previous implementation
All the code related to the enum bindings where in the Core modules.

####### Simple Enumerations
  The bindings will use the "unsafe" form. ([ref](https://discuss.ocaml.org/t/ctypes-enum-how-to-make-it-work/456/4?u=cedlemo) ).

  ```C
  enum letters { AB, CD, EF };
  ```
  become :

  ```ocaml
  type letters =
  | Ab
  | Cd
  | Ef

  (* Unsigned.uint32 -> letters *)
  letters_of_value v =
    if v = Unsigned.UInt32.of_int 0 then Ab
    else if v = Unsigned.UInt32.of_int 1 then Cd
    else if v = Unsigned.UInt32.of_int 2 then Ef
    else raise (Invalid_argument \"Unexpected Letters value\")"

  (* letters -> Unsigned.uint32 *)
  letters_to_value = function
  | Ab -> Unsigned.UInt32.of_int 0
  | Cd -> Unsigned.UInt32.of_int 1
  | Ef -> Unsigned.UInt32.of_int 2

  (* val letters = letters typ *)
  let letters = view
                ~read:letters_of_value
		~write:letters_to_value
		uint32_t
  ```

####### Flags : enumerations for bitwise operations
  The constants of those enumerations are generally used as ORed flags. The idea
  is to define a type with variants for all the constants that the enums contains.

  ```C
  enum letters { AB, CD, EF };
  ```
  become :

  ```ocaml
  type letters =
  | Ab
  | Cd
  | Ef

  type letters_list = letters list

  (* Unsigned.uint32 -> letters *)
  let letters_of_value v =
    if v = Unsigned.UInt32.of_int 0 then Ab
    else if v = Unsigned.UInt32.of_int 1 then Cd
    else if v = Unsigned.UInt32.of_int 2 then Ef
    else raise (Invalid_argument \"Unexpected Letter value\")"

  (* letters -> Unsigned.uint32 *)
  let letters_to_value = function
  | Ab -> Unsigned.UInt32.of_int 0
  | Cd -> Unsigned.UInt32.of_int 1
  | Ef -> Unsigned.UInt32.of_int 2

  (* letters_list -> Unsigned.uint32*)
  let letters_list_to_value flags =
    let rec logor_flags l acc =
    match l with
    | [] -> acc
    | f :: q -> let v = optionflags_to_value f in
      let acc' = logor acc v in
      logor_flags q acc'
    in
    logor_flags flags 0

  (* Unsigned.uint32 -> letters_list *)
   let letters_list_of_value v =
     let open Unsigned.UInt32 in
     let flags = [] in
       if ((logand v (of_int 0)) != zero) then ignore (Ab :: flags);
       if ((logand v (of_int 1)) != zero) then ignore (Cd :: flags);
       if ((logand v (of_int 2)) != zero) then ignore (Ef :: flags);
       flags

  (* val letters_list = letters_list typ *)
  let letters_list = view
                     ~read:letters_list_of_value
		     ~write:letters_list_to_value
		     uint32_t
  ```

###### New implementation
In order to avoid cyclic dependencies at compile time, the idea is to create a module for each enums. For a C enum named `DayOfWeek`, a pair of files called *Day_of_week.mli* and *Day_of_week.ml* are created for example.
####### Simple Enumerations
  The bindings will use the "unsafe" form. ([ref](https://discuss.ocaml.org/t/ctypes-enum-how-to-make-it-work/456/4?u=cedlemo) ).

  ```C
  enum letters { AB, CD, EF };
  ```
  become in a Letters.ml file:

  ```ocaml
  type t =
  | Ab
  | Cd
  | Ef

  (* Unsigned.uint32 -> t *)
  of_value v =
    if v = Unsigned.UInt32.of_int 0 then Ab
    else if v = Unsigned.UInt32.of_int 1 then Cd
    else if v = Unsigned.UInt32.of_int 2 then Ef
    else raise (Invalid_argument \"Unexpected Letters value\")"

  (* t -> Unsigned.uint32 *)
  to_value = function
  | Ab -> Unsigned.UInt32.of_int 0
  | Cd -> Unsigned.UInt32.of_int 1
  | Ef -> Unsigned.UInt32.of_int 2

  (* val t = letters typ *)
  let t_view = view
               ~read:letters_of_value
	       ~write:letters_to_value
	       uint32_t
  ```

####### Flags : enumerations for bitwise operations
  The constants of those enumerations are generally used as ORed flags. The idea
  is to define a type with variants for all the constants that the enums contains.

  ```C
  enum letters { AB, CD, EF };
  ```
  become in a Letters.ml file:

  ```ocaml
  type t =
  | Ab
  | Cd
  | Ef

  type t_list = t list

  (* Unsigned.uint32 -> t *)
  let of_value v =
    if v = Unsigned.UInt32.of_int 0 then Ab
    else if v = Unsigned.UInt32.of_int 1 then Cd
    else if v = Unsigned.UInt32.of_int 2 then Ef
    else raise (Invalid_argument \"Unexpected Letter value\")"

  (* t -> Unsigned.uint32 *)
  let to_value = function
  | Ab -> Unsigned.UInt32.of_int 0
  | Cd -> Unsigned.UInt32.of_int 1
  | Ef -> Unsigned.UInt32.of_int 2

  (* t_list -> Unsigned.uint32*)
  let list_to_value flags =
    let rec logor_flags l acc =
    match l with
    | [] -> acc
    | f :: q -> let v = optionflags_to_value f in
      let acc' = logor acc v in
      logor_flags q acc'
    in
    logor_flags flags 0

  (* Unsigned.uint32 -> t_list *)
   let list_of_value v =
     let open Unsigned.UInt32 in
     let flags = [] in
       if ((logand v (of_int 0)) != zero) then ignore (Ab :: flags);
       if ((logand v (of_int 1)) != zero) then ignore (Cd :: flags);
       if ((logand v (of_int 2)) != zero) then ignore (Ef :: flags);
       flags

  (* val t_list_view = t_list typ *)
  let t_list_view = view
                     ~read:letters_list_of_value
		     ~write:letters_list_to_value
		     uint32_t
  ```