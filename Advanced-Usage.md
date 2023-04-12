`x-search` provides the possibility of implementing custom tasks (readers, processors, searchers) for developers.
`x-search` also offers adjustable result types.
in this chapter, we will provide a full guide of implementing custom tasks and result types.

# Implementing Custom Tasks

Custom tasks must inherit the abstract base class of their intent respectively.
The abstract base classes of the three task types are listed below.

## DataProvider

Tasks that provide data to subsequent tasks must inherit the `xs::task::base::DataProvider<T>` class:

### Example: Provide existing data

The default implementations of data providers read contents from files.
However, it is also possible to implement a data provider that provides data that already exist.

In this example, we implement a data provider that yields `std::string` objects:

```c++
class MyCustomDataProvider : public xs::task::base::DataProvider<std::string> {
 public:
  MyCustomDataProvider(std::vector<std::string>& foreign_data) : xs::task::base::DataProvider<std::string>(1) {
    _data = foreign_data;
  }
  
  std::optional<std::pair<std::string, chunk_index>> getNextData() override {
    if (_index >= _data.size()) {
      return {};
    }
    return {std::make_pair(_data[_index], _index++)};
  }
  
 private:
  std::vector<std::string>& _data;
  size_t _index{0};
};
```

## Inplace-Processor

Tasks that process provided data inplace must inherit the `xs::task::base::InplaceProcessor<T>` class.

In this example, we implement an inplace processor that transforms provided data to lower case:

```c++
class MyCustomInplacePocessor : public xs::task::base::InplaceProcessor<std::string> {
 public:
  MyCustomInplaceProcessor() = default;
  
  void process(std::string* data) override {
    std::transform(str.begin(), str.end(), str.begin(), [](unsigned char c) { return std::tolower(c); });
  }
};
```

## Return-Processor

Tasks that process data and return a final result must inherit the `xs::task::base::ReturnProcessor<T, R>` class.

In this example, we implement a return processor that returns heuristics of the input data (a map with all characters as
keys and the count of this character as value).

```c++
class MyCustomReturnProcessor : public xs::task::base::ReturnProcessor<std::string, std::map<char, size_t>> {
 public:
  MyCustomReturnProcessor() = default;
  
  std::map<char, size_t> process(const std::string* data) {
    std::map<char, size_t> res;
    for (auto& c : *data) {
      if (res.find(c) == res.end()) {
        res.insert({c, 1});
      } else {
        res[c] += 1;
      }
    }
    return res;
  }
};
```

# Implementing Custom Result-Types
The results returned by the ReturnProcessor is passed to a result object managing the partial results created.

Result types must inherit the base result type `xs::result::base::Result<T>`.

In this example, we implement a result type that collects the results returned by `MyCustomReturnProcessor` implemented
in the example above.

```c++
class MyCustomResult : public xs::result::base::Result<std::map<char, size_t>> {
 public:
  MyCustomResult() = default;
  
  std::map<char, size_t>& result() {
    return _result;
  }
  
  void add(std::map<char, size_t> partial_result) override {
    // merge the partial_result into _result
    for (const auto& [key, value] : partial_result) {
      if (_result.find(key) == _result.end()) {
        _result.insert({key, value});
      } else {
        _result[key] += value;
      }
    }
  }
  
  void add(std::map<char, size_t> partial_result, uint64_t id) {
    // id of the partial result is irrelevant here since the order does not matter. Just call the add() method.
    add(std::move(partial_result));
  }
  
  size_t size() const override {
    return _result.size();
  }
  
 private:
  std::map<char, size_t> _result;
};
```

# Creating the `Executor`
Once you have the tasks (DataProvider, Processors, Results) that you want to use, you can use the `Executor` class
for executing the pipeline:

```c++
int main() {
    int num_threads = 2;
    std::vector<std::string> existing_data{
        "the first line",
        "another line",
        "some more content",
        "done!"
    };
    // Create the executor
    xs::Executor<std::string, MyCustomResult, std::map<char, size_t>> executor(
            num_threads,
            std::make_unique<MyCustomDataProvider>(existing_data),
            {std::make_unique<MyCustomInplaceProcessor>()},
            std::make_unique<MyCustomReturnProcessor>(),
            std::make_unique<MyCustomResult>()
        );
    
    // Wait for the Executor to finish
    executor.join();
    
    // print the result
    for (const auto& [ch, count] : executor.getResult()->result()) {
      std::cout << ch << ": " << count << '\n';
    }
}

```