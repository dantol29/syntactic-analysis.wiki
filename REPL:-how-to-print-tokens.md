``  
(* ===================== *)
(* Tokens & Pretty-Print *)
(* ===================== *)

type token =
  | LEFT | RIGHT | DOWN | BLOCK | TAG | FLIPSTANCE
  | BP | FP | FK | BK

let string_of_token = function
  | LEFT -> "[LEFT]"
  | RIGHT -> "[RIGHT]"
  | DOWN -> "[DOWN]"
  | BLOCK -> "[BLOCK]"
  | TAG -> "[TAG]"
  | FLIPSTANCE -> "[FLIPSTANCE]"
  | BP -> "[BP]"
  | FP -> "[FP]"
  | FK -> "[FK]"
  | BK -> "[BK]"

let string_of_seq seq =
  seq |> List.map string_of_token |> String.concat " "

(* ===================== *)
(* Combo Type & Printer  *)
(* ===================== *)

type combo = {
  seq  : token list;
  move : string;
}

let string_of_combo c =
  Printf.sprintf "%-35s → %s" (string_of_seq c.seq) c.move

(* ===================== *)
(* Mini-Test Utilities   *)
(* ===================== *)

let print_header title =
  Printf.printf "\n=== %s ===\n" title

let print_test name f expected =
  let result = f () in
  let pass = result = expected in
  let mark = if pass then "✅" else "❌" in
  Printf.printf "%s %s\n" mark name;
  if not pass then Printf.printf "   expected: %s\n   got:      %s\n" expected result

(* ===================== *)
(* Tests                 *)
(* ===================== *)

let () =
  print_header "String conversions";

  print_test "Token LEFT"
    (fun () -> string_of_token LEFT)
    "[LEFT]";

  print_test "Sequence"
    (fun () -> string_of_seq [LEFT; RIGHT; FP])
    "[LEFT] [RIGHT] [FP]";

  print_header "Combos";

  let c1 = { seq = [LEFT; RIGHT; FP]; move = "Fireball (Johnny Cage)" } in
  let c2 = { seq = [RIGHT; RIGHT; RIGHT; BP]; move = "Finisher (Johnny Cage)" } in

  print_test "Combo pretty"
    (fun () -> string_of_combo c1)
    "[LEFT] [RIGHT] [FP]                 → Fireball (Johnny Cage)";

  print_test "Two combos different"
    (fun () -> if c1.move <> c2.move then "diff" else "same")
    "diff";

  print_header "Manual listing";

  List.iter
    (fun c -> Printf.printf "%s\n" (string_of_combo c))
    [c1; c2];


``