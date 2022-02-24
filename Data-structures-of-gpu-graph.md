
![image](https://user-images.githubusercontent.com/25142117/155467447-bcabe0d7-f9d0-487e-83cc-253b69ec8586.png)


## topology

## program
```cpp
struct program {
    uint32_t prog_id = 0;
    engine& _engine;
    std::unique_ptr<kernels_cache> _kernels_cache;
    std::list<program_node*> inputs;
    std::vector<program_node*> outputs;
    nodes_ordering processing_order;
    std::unique_ptr<pass_manager> pm;
    std::map<primitive_id, std::shared_ptr<program_node>> nodes_map;
}
```

## program_node

## network

## primitive_inst