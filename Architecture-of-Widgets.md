## Introduction
In software-development the choice of a proper architecture is a crucial step in making sure the project can be maintained and in making sure that new functionality can be integrated without trouble. The QtModularUiPack was developed with a particular architecture in mind, the **ModelViewViewModel (MVVM)-Design Pattern** (https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel).
There is a lot that can be said about the MVVM-paradigm but its central principles are simple: decoupling of business-logic and user interface, top-to-bottom visibility only. The latter just means that the view (user-interface) can see the view-model and the view-model can see the model but not vice-versa.
Being built following the paradigm of MVVM very closely, modular applications as well as single-window applications work best when also following this.
The module has built in many aids to make even programmers who are unfamiliar with the concepts of MVVM comfortable of using it.
Let us illustrate the MVVM-principles with a simple application.

## Model
We start by creating the business logic of a simple application. The application here will be a simple calculator. Either copy and paste or write the following code
```python
OP_ADD = '+'
OP_SUB = '-'
OP_MUL = '*'
OP_DIV = '/'

PRECEDENT_OPS = [OP_MUL, OP_DIV]


class CalculatorModel(object):
    """
    This is the model of the calculator: Note that there is absolutely no care taken of any view related issues
    """

    def __init__(self):
        self.operands = [0]     # store the operands of the expression for evaluation
        self.operations = list()    # store the operations to apply to the operands

    def clear(self):
        """
        Reset the calculator to zero
        """
        self.operands = [0]
        self.operations = list()

    @staticmethod
    def apply_op(operation, number1, number2):
        """
        Apply operation on two numbers
        :param operation: text representing operation
        :param number1: first operand
        :param number2: second operand
        """
        if operation == OP_ADD:
            return number1 + number2
        elif operation == OP_SUB:
            return number1 - number2
        elif operation == OP_MUL:
            return number1 * number2
        elif operation == OP_DIV:
            return number1 / number2    # the view model will take care of handling exceptions from zero division
        return 0

    def evaluate(self):
        """
        Evaluate the expression stored in the calculator
        :return: result of the calculation
        """
        result = self.operands[0]   # get first number (result if no operations have been added)

        # get all operations which have to be evaluated first: *, /
        precedent_ops_idx = [i for i in range(len(self.operations)) if self.operations[i] in PRECEDENT_OPS]

        # evaluate terms which have priority
        shift = 0
        for i in precedent_ops_idx:
            result = self.apply_op(self.operations[i], self.operands[i + shift], self.operands[i + 1 + shift])
            self.operands[i + shift] = result
            del self.operands[i + 1 + shift]
            shift -= 1

        # remove all operations which were already used
        self.operations = [self.operations[i] for i in range(len(self.operations)) if self.operations[i] not in PRECEDENT_OPS]

        # evaluate the remaining terms
        shift = 0
        for i in range(len(self.operations)):
            result = self.apply_op(self.operations[i], self.operands[i + shift], self.operands[i + 1 + shift])
            self.operands[i + shift] = result
            del self.operands[i + 1 + shift]
            shift -= 1

        self.clear()    # clear calculator
        self.operands[0] = result   # use result as initial value
        return result


if __name__ == '__main__':
    # Test calculator
    calc = CalculatorModel()
    calc.operands = [36, 8, 2, 4, 4, 5]
    calc.operations = ['+', '/', '*', '/', '+']
    print(calc.evaluate())  # should give 45.0     
```
The code above defines a class that represents a calculator. The lists "operands" and "operations" can be used to define what the result of "evaluate()" will be. Running this script should produce the number 45 (36+8/2*4/4+5). There is absolutely no care taken of how the data is represented which is will be taken care of by the other two layers of the application.
Having the code separated in this way enables us to freely change the front-end while keeping the same business logic.

## View Model
The view-model is often the part which confuses beginners the most. While the separation between UI (view) and business logic (model) seems quite natural this additional layer between them seems strange. Indeed, the view-model is sometimes presented as producing overhead and redundancy which is often used to criticize the MVVM design pattern. While these complaints certainly cannot be dismissed entirely here we will discuss an example which should serve to illustrate how the view-model can be used to bridge the gap between the model and view layers. Either copy and paste or write the following code
```python
from QtModularUiPack.ViewModels import BaseViewModel
from calculator_model import CalculatorModel


class CalculatorViewModel(BaseViewModel):
    """
    The view model is the data-context for the view: It formats the data in order to be presented
    and communicated with the model
    """

    @property
    def display_content(self):
        """
        Gets the content to be displayed in the display of the calculator
        """
        if self._has_error:     # check error flag
            self._has_error = False     # reset error flag
            return 'ZERO DIVISION ERROR'    # get error message

        # build display string from model data
        content = (''.join(['{}'+op for op in self._calculator.operations])+'{}').format(*self._calculator.operands)
        return content

    def __init__(self):
        super().__init__()  # initialize data-context
        self._calculator = CalculatorModel()    # create instance of model
        self._has_error = False     # initialize error flag

    def enter_number(self, number):
        """
        Add digit to current number
        :param number: digit
        """
        value = self._calculator.operands[-1]    # get last number of expression in display
        self._calculator.operands[-1] = 10 * value + number     # shift last number and add new digit
        self.notify_change('display_content')   # notify view about change

    def enter_operator(self, operator):
        """
        Add operator to expression
        :param operator: +, -, *, /
        """
        self._calculator.operations.append(operator)    # append operator
        self._calculator.operands.append(0)     # append zero in order for the expression to stay valid
        self.notify_change('display_content')   # notify view about change

    def clear(self, *args):
        """
        Set expression to zero
        :param args: Argument needed to be valid Qt slot
        """
        self._calculator.clear()
        self.notify_change('display_content')   # notify view about change

    def evaluate(self, *args):
        """
        Evaluate current expression
        :param args: Argument needed to be valid Qt slot
        """
        try:
            self._calculator.evaluate()     # evaluate expression in model
        except ZeroDivisionError:   # catch zero-division errors
            self._calculator.clear()    # clear calculator
            self._has_error = True      # set error flag to true

        self.notify_change('display_content')   # notify view about change

```
In this code we start by importing the "BaseViewModel" from the QtModularUiPack. By inheriting this class we give the view model access to notify the UI about variable changes. The private variable "self._calculator" holds reference to the model. Reading through the code will show that there are no calculations being performed apart from the digits being added in "add_number()". When the method "evaluate()" is called, the call gets forwarded to the model which produces a result. After this the view-model alerts the view about new data being ready for display by calling "self.notify_change('display_content')". This will cause the view to query the variable "display_content". This variable also is noteworthy as it is actually a method with a @property decorator. This decorator which is part of the python library enables the implementation of variables with getter- and setter-methods. Here, we use this to compile a string for the display from the data in the model. This is the intended purpose of the view-model, to fetch data from the model and prepare it for the view. In a lot of cases this will look probably more like this
```python
@property
def name(self):
    return self._model.name

@name.setter
def name(self, value):
    self._model.name = value
    self.notify_change('name')

@property
def age(self):
    return self._model.age

@age.setter
def age(self, value):
    self._model.age = value
    self.notify_change('age')
```
Here we see the view-model as just feeding through variables from the view to the model also adding the notification. It is these feed-through patterns which are often criticized as overhead.
While the view-model provides a data-context which is specifically tailored to the view it is still not handling any display methods or rendering. This will be done by the view.

## View