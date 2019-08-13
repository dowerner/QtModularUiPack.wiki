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

    name = 'calculator'     # this will be the variable name of this data-context in context-aware data-contexts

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
Having set up the application to do calculations and provide data ready to be displayed we only need to implement the UI. This is of course not an easy task and there are plenty of considerations that should be made while implementing a proper UI. This example will just serve to illustrate how to connect the view to the view-model and get it to work. Either copy and paste or write the following code
```python
from QtModularUiPack.Widgets import EmptyFrame
from calculator_view_model import CalculatorViewModel
from calculator_model import OP_ADD, OP_SUB, OP_MUL, OP_DIV
from PyQt5.QtWidgets import QGridLayout, QPushButton, QLabel
from PyQt5.QtCore import Qt


class CalculatorView(EmptyFrame):
    """
    This is the view of the calculator: By inheriting EmptyFrame this widget can be used as a standalone application
    or as a widget inside a modular application. It is also compatible to be used in any other PyQt application.

    Binding: EmptyFrame can use child classes which inherit from BaseViewModel or BaseContextAwareViewModel as data-context
        PyQt widgets (QLabel, QPushButton, QCheckBox, ...) have setter methods like "setText", "setValue", etc.
        Classes derived from EmptyFrame can bind variable name from the data-context to those setter methods e.g.:

            help_box = QLabel()
            helpful_check = QCheckBox('This was helpful')
            self.binding.set_binding('help_text', help_box, 'setText')
            self.binding.set_binding('was_helpful', helpful_check, 'setChecked')

        This would create two widgets (help_box, helpful_check) and bind them to the variables "help_text" and "was_helpful".
        The binding manager makes sure that proper data-type conversion is made.

        The bindings are bidirectional meaning that for instance checking the checkbox on the UI which is bound to
        a variable in the data-context will change the variable in the data-context.
    """

    name = 'simple calculator'      # by overwriting this constant we change the standalone application default title

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)   # initialize EmptyFrame
        self.data_context = CalculatorViewModel()   # add view model as data context to which this widget binds

        main_layout = QGridLayout()     # create grid layout for display and calculator buttons
        self.setLayout(main_layout)

        display = QLabel()  # use QLabel as display
        self.bindings.set_binding('display_content', display, 'setText')    # bind variable "display_content" to QLabel
        main_layout.addWidget(display, 0, 0, 1, 4, Qt.AlignCenter)

        # add the buttons for the digits
        num = 1
        for i in range(3):
            for j in range(3):
                num_button = QPushButton(str(num))
                num_button.clicked.connect(lambda click_arg, x=num: self.data_context.enter_number(x))
                main_layout.addWidget(num_button, i + 1, j)
                num += 1
        num_button = QPushButton('0')
        num_button.clicked.connect(lambda click_arg: self.data_context.enter_number(0))
        main_layout.addWidget(num_button, 4, 1)

        # add the buttons for the operations
        operations = [OP_ADD, OP_SUB, OP_MUL, OP_DIV]
        for i in range(len(operations)):
            op = operations[i]
            op_button = QPushButton(op)
            op_button.clicked.connect(lambda click_arg, x=op: self.data_context.enter_operator(x))
            main_layout.addWidget(op_button, i + 1, 3)
        clear_button = QPushButton('clear')
        clear_button.clicked.connect(self.data_context.clear)
        evaluate_button = QPushButton('evaluate')
        evaluate_button.clicked.connect(self.data_context.evaluate)
        main_layout.addWidget(clear_button, 5, 0, 1, 2, Qt.AlignCenter)
        main_layout.addWidget(evaluate_button, 5, 2, 1, 2, Qt.AlignCenter)
```
First, we import the "EmptyFrame" class from the QtModularUiPack. The inheritance of this class provides access to the "BindingManager" that will handle changes from view-mode to view and vice-versa. "EmptyFrame" itself inherits "BindableWidget". In the "__init__" method the data-context of the widget is set to the one we have implemented earlier. Apart from that the widget can be implemented in the same way like any other PyQt5 widget. Note how the buttons clicked-signals are connected to the methods in the view-model. The way the display is bound to the view-model illustrates the usage of the bindings.
```python
self.bindings.set_binding(variable_name='display_content', widget=display, widget_attribute_setter='setText')
```
Since PyQt5 does not make use of the @property decorator the "setText, setValue, etc." methods have to be specified. Since most widgets have many different setters it has to be specified which one should be used by the binding. It is possible to bind different variable to different setters of the same widget. Refer to the PyQt5 documentation to get the full description of the widgets and their setter-methods (https://www.riverbankcomputing.com/static/Docs/PyQt5/). Since PyQt5 is a wrapper of a C++ library some care has to be taken of the types of variables which are used for binding. The binding-manager will automatically type-cast numbers into strings when for instance the "setText" setter is used in combination with a number holding variable in the view-model.
It is also possible to supply operations to be performed on the bound variables prior to being used.
```python
# imagine a run button that should be disabled when the procedure it starts is running
self.bindings.set_binding('procedure_running', run_button, 'setEnabled', operation=lambda x: not x)

# in this example we bind the label to a list and use the "len" method to display the length
self.bindings.set_binding('some_list', length_label, 'setText', operation=lambda x: len(x))

# in this example we demonstrate the inverse-operation that can be used to change the widget value before updating the view-model
self.bindings.set_binding('stuff_is_locked', unlock_checkbox, 'setChecked', operation=lambda x: not x, inv_op=lambda x: not x)
```
It is good practice to have the view-model supply the variables in the correct format for data-binding. Still, if multiply widgets bind to the same variable but depend on it differently, operations can prohibit redundancy.
```python
# Lets consider a run- and stop button which depend on the same variable but in differing ways
self.bindings.set_binding('procedure_running', run_button, 'setEnabled', operation=lambda x: not x)
self.bindings.set_binding('procedure_running', stop_button, 'setEnabled')
```
## Running the Calculator
To run the calculator, create a new file and write the following code
```python
from calculator_view import CalculatorView
CalculatorView.standalone_application()     # launch widget as standalone application
```
This should produce the following window:

![simple_calc](https://github.com/dowerner/QtModularUiPack/blob/master/doc/images/simple_calc.png)

## Using the Widget in a Modular Application
To use this newly created widget in the context of a modular application, supply the path of the directory containing the widget to the "standalone_application" method of the ModularApplication class.
```python
from QtModularUiPack.Widgets import ModularApplication
ModularApplication.standalone_application(title='Modular Application', frame_search_path=PATH_OF_FRAME_DIRECTORY)
```
Context aware widgets and classes which inherit "BaseExperiment" can now access this frame as well.

![simple_calc](https://github.com/dowerner/QtModularUiPack/blob/master/doc/images/simple_calc_modular.png)