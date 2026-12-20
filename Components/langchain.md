# SigmaOS-langchain

**Engine:** `Rust`  
**Category:** AI Framework  
**Language:** 

LangChain AI framework compatibility layer for SigmaOS

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-langchain

## API surface

- enum `ModelType`
- enum `MemoryType`
- struct `Model`
- struct `Prompt`
- struct `Message`
- struct `Chain`
- enum `LangchainError`
- struct `Langchain`
- fn `new()`
- fn `add_model()`
- fn `remove_model()`
- fn `get_model()`
- fn `list_models()`
- fn `model_count()`
- fn `add_prompt()`
- fn `remove_prompt()`
- fn `get_prompt()`
- fn `list_prompts()`
- fn `prompt_count()`
- fn `add_chain()`
- fn `remove_chain()`
- fn `get_chain()`
- fn `get_chain_mut()`
- fn `list_chains()`
- fn `chain_count()`
- fn `add_message()`
- fn `state_path()`
- fn `save_to()`
- fn `load_from()`
