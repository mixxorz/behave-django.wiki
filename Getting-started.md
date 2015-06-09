# behave-django
Behave BDD integration for Django

## Installation

Install using pip

```bash
$ pip install behave-django
```
    
Add `behave_django` to your `INSTALLED_APPS`

```python
INSTALLED_APPS += ('behave_django',)
```

Create the features directory in your project's root directory. (Next to `manage.py`)

```
features/
    steps/
        your_steps.py
    environment.py
    your-feature.feature
```

Setup your `environment.py` file

```python
from behave_django import environment

def before_scenario(context, scenario):
    environment.before_scenario(context, scenario)

def after_scenario(context, scenario):
    environment.after_scenario(context, scenario)
```

Run `python manage.py behave`

```
$ python manage.py behave
Creating test database for alias 'default'...
Feature: Running tests # features/running-tests.feature:1
  In order to prove that behave-django works
  As the Maintainer
  I want to test running behave against this features directory
  Scenario: The Test                       # features/running-tests.feature:6
    Given this step exists                 # features/steps/running_tests.py:4 0.000s
    When I run "python manage.py behave"   # features/steps/running_tests.py:9 0.000s
    Then I should see the behave tests run # features/steps/running_tests.py:14 0.000s

1 features passed, 0 failed, 0 skipped
1 scenarios passed, 0 failed, 0 skipped
3 steps passed, 0 failed, 0 skipped, 0 undefined
Took.010s
Destroying test database for alias 'default'...
```

## Usage

#### Web Browser Automation
You can access the test HTTP server from your preferred web automation library via `context.base_url`. Normally, this would be set to `http://localhost:8081`.

Example:
```python
# Using Splinter
@when(u'I visit "{url}"')
def visit(context, url):
    context.browser.visit(context.base_url + url)
```

Alternatively, there is a helper function `context.get_url()` that helps you get absolute URLs for your Django project. It takes an absolute path, a view name, or a model as an argument, similar to [django.shortcuts.redirect](https://docs.djangoproject.com/en/dev/topics/http/shortcuts/#redirect).

Examples

```python
context.get_url()
# Returns context.base_url
context.get_url('/absolute/url/here')
# Returns context.base_url + '/absolute/url/here'
context.get_url('view-name')
# Returns context.base_url + reverse('view-name')
context.get_url('view-name', 'with args', and='kwargs')
# Returns context.base_url + reverse('view-name', 'with args', and='kwargs')
context.get_url(model_instance)
# Returns context.base_url + model_instance.get_absolute_url()
```


        
#### Database transactions per scenario
Each scenario is run inside a database transaction, just like your regular TestCases. So you can do something like:

```python
@given(u'user "{username}" exists')
def create_user(context, username):
    # This won't be here for the next scenario
    User.objects.create_user(username=username, password-'correcthorsebatterystaple')
```

And you don't have to clean the database yourself. :grinning: 

#### Django's testing client
Attached to the context is an instance of TestCase. You can access it via `context.test`. This means you can do things like use Django's testing client.

```python
# Using Django's testing client
@when(u'I visit "{url}"')
def visit(context, url):
    response = context.test.client.get(url)
```

#### unittest + Django assert library
Additionally, you can utilize unittest and Django's assert library.

```python
@when(u'I should see "{text}"')
def visit(context, text):
    response = context.response # from previous step
    context.test.assertContains(response, text)
```

#### Behave command line options
You can use regular behave command line options with the behave management command.

```bash
$ python manage.py behave --tags @wip
```

#### Behave configuration file
You can use behave's configuration file. Just create a `behave.ini`/`.behaverc` file in your project's root directory and behave will pick it up. You can read more about it [here](https://pythonhosted.org/behave/behave.html#configuration-files).

For example, if you want to have your features directory somewhere else. In your .behaverc file, you can put

```INI
[behave]
paths=my_project/apps/accounts/features/
      my_project/apps/polls/features/
```

Behave should now look for your features in those folders.

#### Fixture loading

behave-django can load your fixtures for you per feature/scenario. In `environment.py`, before the call to behave-django's `environment.before_scenario()`, we can load our context with the fixtures array.

```python
def before_scenario(context, scenario):
    context.fixtures = ['user-data.json']
    environment.before_scenario(context, scenario)
```

This fixture would then be loaded before every scenario.

If you wanted different fixtures for different scenarios:

```python
def before_scenario(context, scenario):
    if scenario.name == 'User login with valid credentials':
        context.fixtures = ['user-data.json']
    elif scenario.name == 'Check out cart':
        context.fixtures = ['user-data.json', 'store.json', 'cart.json']
    environment.before_scenario(context, scenario)
```

You could also have fixtures per Feature too

```python
def before_feature(context, feature):
    if feature.name == 'Login':
        context.fixtures = ['user-data.json']
        # This works because behave will use the same context for everything below Feature. (Scenarios, Outlines, Backgrounds)

def before_scenario(context, scenario):
    # You wouldn't need to change anything
    environment.before_scenario(context, scenario)
```

Of course, since `context.fixtures` is really just a list, you can mutate it however you want, up until the behave-django hook `environment.before_scenario()`.
