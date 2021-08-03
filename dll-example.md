Implementation.h
```
#pragma once
#include <vector>
#include <string>
// Include needed Interpreter dependencies Here...
#include "Interpreter/Type.h"
#include "Interpreter/Int.h"
#include "Interpreter/Bool.h"
#include "Interpreter/Tuple.h"
#include "Interpreter/Void.h"
#include "Interpreter/InvalidOperationException.h"

#define DLLEXPORT __declspec(dllexport)
extern "C" DLLEXPORT const std::vector<std::string> functions;

// Declare your functions here...
extern "C" DLLEXPORT Type* printSomething(Type* params);
extern "C" DLLEXPORT Type* isEven(Type* params);
extern "C" DLLEXPORT Type* max(Type* params);
```

Implementation.cpp
```
#include "Implementation.h"

// Add names of exported functions here...
const std::vector<std::string> functions = {"printSomething", "isEven", "max"};

// Define your functions here...
Type* printSomething(Type* params)
{
    if(params->getType() != UNDEFINED)
        throw InvalidOperationException("Invalid argument count");
    std::cout << "hello world!";
    return new Void();
}

Type* isEven(Type* params)
{
    if(params->getType() != INT)
        throw InvalidOperationException("Argument should be an int");
    return new Bool(((Int*)params)->getValue() % 2 == 0);
}

Type* max(Type* params)
{
    if(params->getType() != TUPLE)
        throw InvalidOperationException("Should have at least two arguments");
    int maxValue = INT_MIN;
    for(Type*& type : *(Tuple*)params)
    {
        if(type->getType() != INT)
            throw InvalidOperationException("All arguments have to be ints");
        if(maxValue < ((Int*)type)->getValue())
            maxValue = ((Int*)type)->getValue();
    }
    return new Int(maxValue);
}
```
