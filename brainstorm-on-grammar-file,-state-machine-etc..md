## Combo Input Grammar

By having this grammar file:

[BP] [BP] [TT] [FP] = Claw Slam (Freddy Krueger)  
[BP] = Knockdown (Sonya)[BP] = Fist of Death (Liu Kang)    
[BP] [FP] = Saibot Blast (Noob Saibot)  
[BP] [FP] = Active Duty (Jax)  


we assume this finite state machine:

```mermaid
stateDiagram-v2

%% Initial
[*] --> Idle

%% First input
Idle --> S_BP: [BP]

%% After [BP] — immediately output the two moves, but remain active for further input
state "After [BP]" as S_BP {
  [*] --> Emit_BP
  Emit_BP: / Output "Knockdown (Sonya)\nFist of Death (Liu Kang)"
}
S_BP --> S_BP_BP: [BP]
S_BP --> S_BP_FP: [FP]

%% After [BP] -> [FP] — output both moves
state "After [BP]->[FP]" as S_BP_FP {
  [*] --> Emit_BP_FP
  Emit_BP_FP: / Output "Saibot Blast (Noob Saibot)\nActive Duty (Jax)"
}

%% After [BP] -> [BP]
state "After [BP]->[BP]" as S_BP_BP
S_BP_BP --> S_BP_BP_TT: [TT]

%% After [BP] -> [BP] -> [TT]
state "After [BP]->[BP]->[TT]" as S_BP_BP_TT
S_BP_BP_TT --> S_BP_BP_TT_FP: [FP]

%% After [BP] -> [BP] -> [TT] -> [FP] — output the move
state "After [BP]->[BP]->[TT]->[FP]" as S_BP_BP_TT_FP {
  [*] --> Emit_BP_BP_TT_FP
  Emit_BP_BP_TT_FP: / Output "Claw Slam (Freddy Krueger)"
}