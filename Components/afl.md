# SigmaOS-afl

**Engine:** `testing`  
**Category:** Testing  
**Language:** rust

GitHub description is a placeholder; component scope remains unclassified.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-afl

## API surface

- struct `CampaignConfig`
- struct `CampaignStats`
- struct `Campaign`
- struct `CorpusEntry`
- struct `CorpusStats`
- struct `Corpus`
- struct `CoverageEdge`
- struct `CoverageStats`
- struct `CoverageMap`
- struct `Crash`
- struct `CrashDedup`
- struct `ManagerOptions`
- struct `ManagerStatistics`
- struct `FuzzManager`
- struct `ManagerExport`
- struct `SimpleRng`
- struct `Mutator`
- struct `Options`
- struct `TargetConfig`
- struct `FuzzTarget`
- enum `CampaignState`
- enum `CrashType`
- enum `CrashSeverity`
- enum `MutationStrategy`
- enum `MutationOp`
- enum `Mode`
- enum `TargetState`
- fn `add_corpus()`
- fn `add_corpus_entry()`
- fn `add_crash()`
- fn `add_dictionary_word()`
- fn `add_edge()`
- fn `add_entry()`
- fn `add_register()`
- fn `add_strategy()`
- fn `add_target()`
- fn `clear()`
- fn `clear_crashes()`
- fn `create_campaign()`
- fn `create_corpus()`
- fn `exceeded_max_iterations()`
- fn `exceeded_max_time()`
- fn `export_data()`
- fn `fail()`
- fn `gen_arith()`
- fn `gen_range()`
- fn `gen_u8()`
- fn `get_age_seconds()`
- fn `get_campaign()`
- fn `get_campaign_coverage()`
- fn `get_campaign_mut()`
- fn `get_campaigns_by_state()`
