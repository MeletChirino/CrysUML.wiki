# How to use CrysUML

Since this is a code base application that follows a [method](Method) There are plenty of fixed using, basically we will be able to change parameters to have a fixed output that help us planning our project.

# Client Needs

Client needs will be stored as a list instances having every single element, at least, a name(a unique one), a verbose name(name but written nicely) and a description. Optional arguments are `color` and links to another need. This will all be stored in `exigences.py` in root folder.

```python
exigences_list = [
    exigence(
        name = "my_need",
        verbose_name = "My Need",
        description = "This is an exemple of what you can write as description",
        color = "#red",
    ),
        exigence(
        name = "second_need",
        verbose_name = "A Second Need",
        description = "This is an exemple of what you can write as description",
        links = [
            link(exigence="my_need")
        ]
    ),
        exigence(
        name = "third_need",
        verbose_name = "A Third Need",
        description = "This is an exemple of what you can write as description",
        links = [
            link(exigence="my_need"),
            link(exigence="second_need"),
        ]
    ),
]
```

# Use Case Diagram

For a Use Case diagrams we will need actors and cases. We will create actors in `actors.py`

```python

```

Use case have a particular way to work. First of all we must create the cases in `cases.py` like this

```python
```