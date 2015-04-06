# behave-django
Behave BDD integration for Django

## Installation

Install using pip

```bash
pip install behave-django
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
        
#### Database transactions per scenario
Each scenario is run inside a database transaction, just like your regular TestCases. So you can do something like:

```python
@given(u'User exists')
def create_user(context):
    # This won't be here for the next scenario
    User.objects.create_user(username='mixxorz', password-'thebestpassword')
```

#### Django's testing client
Attached to the context is an instance of a TestCase. You can access this via `context.test`. This means you can do things like use Django's testing client.

```python
# Using Django's testing client
@when(u'I visit "{url}"')
def visit(context, url):
    response = context.test.client.get(url)
```

#### unittest + Django assert library
Additionally, you can also utilize the unittest and Django assert library.

```python
@when(u'I visit "{url}"')
def visit(context, url):
   	response = context.test.client.get(url)
    context.test.assertEqual(response.status_code, 200)
    context.test.assertContains(response, 'Behave Django works')
```

#### Behave command line options
You can use your regular behave command line options as arguments to the behave management command

```bash
python manage.py behave --tags @wip
```

#### Behave configuration file
The use of behave's configuration file is supported. Just create a behave.ini/.behaverc file in your project's root directory and behave will read it. You can read more about it [here](https://pythonhosted.org/behave/behave.html#configuration-files).

If for example, you want to have you features directory somewhere else, in your .behaverc file, you could have

```INI
[behave]
paths=my_project/apps/accounts/features/
      my_project/apps/polls/features/
```
          
Notice that you can have multiple feature directories.

If you're on Windows, this would be a good place to set `color=yes` to enable colorized output. (Because BDD just isn't the same without the colors :wink: )