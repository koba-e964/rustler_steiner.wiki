## TODOs

- [x] Separate dp into chunks
- [x] Add non-yielding version
- [ ] Add datasets (ref: http://steinlib.zib.de/showset.php?B)
- [x] Port the tester in https://rhye.org/post/native-scheduling-erlang/ (in Erlang) to Elixir
- [x] Use `enif_consume_timeslice` ([`schedule::consume_timeslice`](https://docs.rs/rustler/0.22.0-rc.0/rustler/schedule/fn.consume_timeslice.html)) and yield when it truly needs to
- [x] Add CI (GitHub Actions or Travis CI. GitHub Actions is better now?)
- [x] Add some kinds of tests that run for 10~15 secs to check scheduling is correctly working (like Erlang's Common Tests)
- [ ] Use resources to manage memory
