# Orca Next Steps

To play with init_generator:
add_global
add_function (add type)
For instr_generator, orca wants:
a way to attach injected code with the InstrumentatType Enum (like a Vec<Body> field)
Think more about constant folding, what we need to provide for fold_expr (seems like what the original func_info is for). What orca basically needs is to look up 0 for a call 0 (target_fn_type target_imp_name )
You want something like
```rust
curr_instr.inject_before().block(|block| {
  //block instructions
})
```
or
```rust
curr_instr.inject_before().i32_const(0).i32_const(0).i32_add();
```

Discussion on alt
`curr_instr.save_args() -> [(LocalId, ValType)]`
`curr_instr.inject_alt().if().instr().else().restore_args()`
`restore_args([(LocalId, ValType)])`
