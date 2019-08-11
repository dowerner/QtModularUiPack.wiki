## Introduction
In software-development the choice of a proper architecture is a crucial step in making sure the project can be maintained and in making sure that new functionality can be integrated without trouble. The QtModularUiPack was developed with a particular architecture in mind, the **ModelViewViewModel (MVVM)-Design Pattern** (https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel).
There is a lot that can be said about the MVVM-paradigm but its central principles are simple: decoupling of business-logic and user interface, top-to-bottom visibility only. The latter just means that the view (user-interface) can see the view-model and the view-model can see the model but not vice-versa.
Being built following the paradigm of MVVM very closely, modular applications as well as single-window applications work best when also following this.
The module has built in many aids to make even programmers who are unfamiliar with the concepts of MVVM comfortable of using it.
Let us illustrate the MVVM-principles with a simple application.

## Model
We start by creating the business logic of a simple application. The application here will be a simple calculator. Either copy and paste or write the following code
```
import numpy as np

class CalculatorModel(object):
     
```

## View Model

## View