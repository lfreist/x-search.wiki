`x-search` provides the possibility of implementing custom components (readers, processors, searchers) for developers.
`x-search` also offers adjustable result types.
in this chapter, we will provide a full guide of implementing custom components and result types.

# Implementing Custom Components
Custom components must inherit the abstract base class of their intend respectively.
The abstract base classes of the three component types are listed below.

## DataProvider
Components that provide data to subsequent tasks must inherit the `xs::task::base::DataProvider<T>` class.

## Inplace-Processor
Components that process provided data inplace must inherit the `xs::task::base::InplaceProcessor<T>` class.

## Return-Processor
Components that process data and return a final result must inherit the `xs::task::base::ReturnProcessor<T>` class.

# Implementing Custom Result-Types