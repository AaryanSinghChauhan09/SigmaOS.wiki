# SigmaOS-adaptability

**Engine:** `sources_manager`  
**Category:** Package Management  
**Language:** rust

Provides adaptability assessment for systems, applications, and organizations, including flexibility metrics, adaptation strategies, and resilience analysis.

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-adaptability

## API surface

- enum `AdaptabilityDomain`
- enum `AdaptabilityLevel`
- struct `AdaptabilityMetric`
- struct `AdaptabilityAssessment`
- enum `SubjectType`
- struct `AdaptabilityStrategy`
- enum `StrategyPriority`
- struct `AdaptabilityTracker`
- struct `AdaptabilityStatistics`
- fn `new()`
- fn `initialize()`
- fn `create_assessment()`
- fn `add_metric_to_assessment()`
- fn `generate_recommendations()`
- fn `get_assessment()`
- fn `get_all_assessments()`
- fn `get_assessments_by_subject_type()`
- fn `get_assessments_by_level()`
- fn `get_assessment_history()`
- fn `add_strategy()`
- fn `get_strategy()`
- fn `get_all_strategies()`
- fn `get_strategies_by_domain()`
- fn `get_strategies_by_priority()`
- fn `search_assessments()`
- fn `calculate_adaptability_trend()`
- fn `get_statistics()`
- fn `export_data()`
- fn `import_data()`
- fn `save_to()`
- fn `load_from()`
- struct `AdaptabilityExport`
