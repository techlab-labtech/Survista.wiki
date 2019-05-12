# A Quick Summary of The Problem

Surveys and the questions on them change. This is a fact as times change and different questions need to be asked in order to get the data which can accurately reflect how people feel about a certain topic. The way that a survey changes itself is really useful data. It can show us how people's and organization's priorities shift over time. Not to mention it is really useful to be able to revert back to previous versions of a survey without hassle.

Thus we need someway to version control surveys on the system and more so how to implement the necessary graph structure in the database to ensure that this is an efficient process.

## What Defines a Version

This might seem like a trivial question. I find however that this needs to be clearly defined because there is multiple ways that a feature like this can be implemented.

A version is a state of a survey where the overall information contained is not the same as any previous or future states of the survey. In simple words no two versions can have exactly the same information.

Thus any time a question is changed (a new version of a question is created) or an item such as the title has changed a new version of the survey is created.

So the cases to creating a new version of a survey are as follows

- A new version of a question is created that is within a survey
- A new question is added to a survey
- A question is removed from a survey 
- A changeable piece of information within the survey such as the title is changed

# A Way to Implement this is in a Graph

We can define four node labels

### Survey 
A node representing the survey itself. This Node ties together all versions to the survey. The information contained within this node is not subject to versioning meaning any fields here are immutable.

```python
# This node is structured meaning that no fields can be added after definition
class Survey(StructuredNode):
    nodeId # type: str, a unique hash for this node
    language #type: str, the language of the survey. Only English or French supported currently
    slug  # type: str, a unique human memorizable string e.g. flying_panda
    addedOn # type: datetime, the date and time the survey was added
```

### SurveyVersion
A node representing a version or state of the survey. This Node can only exist when linked to the survey. Fields in this Node are subject to versioning (goes without saying I guess)

```python
# This node is semistructured meaning that additional fields can be added after the definition of this Node
class SurveyVersion(SemiStructuredNode):
    nodeId # type: str, a unique hash for this node
    currentVersion # type: boolean, a switch denoting whether or not this is the current state of the survey
    title # type: str, the title of the survey
```

### Relationships between Survey, SurveyVersion and themselves

![Survey and SurveyVersion relationhships](https://i.imgur.com/KjHm2mB.jpg)

This image describes the relationships that Survey and SurveyVersion nodes have. The relationship Relates_To is out of scope for this page. 

A survey has a one to many relationship between itself and its versions denoted by the name Version.

Here it is defined in code 

``` python
# Relationships can only be structured... no adhoc fields may be added outside the definition 
class Version(StructuredRel):
    addedOn # type: datetime, denotes the date and time a new version was linked to the Survey
```

A SurveyVersion has a uni directional relationship with itself called Previous. This relationship allows us to store the history of the versions rather than just looking at the datetime in the Version relationship as this is unreliable. To demonstrate imagine we are on a version and wish to revert back to the previous version. If there was not the Previous relationship we would have to assume that it is the SurveyVersion in which the date of the addedOn field of the Version relationship between Survey and that SurveyVersion node comes immediately before the node we wish to revert from. However, this is not always the case. The previous active version may have not been the version immediately before according to the addedOn field, it may be a much older version. Thus the Previous version is essential to storing the history of version progression. 

The Previous relationship does not have any fields and will be implemented directly in the SurveyVersion class.

This same structure can be replicated for question versioning. So putting the graph all together

![Survey and Question Versioning Graph](https://i.imgur.com/zUHXoLi.jpg)

You may have noticed the many to many relationship between SurveyVersion and QuestionVersion represented by the name Has_Question and wondered how this may work. If two Surveys have the same question and a new version of the Question is created for one survey... is it then updated for the other survey? The answer in this case is yes as in the application you will have to specify that the question is the same for example by adding it from a list of questions otherwise even if a question is exactly the same they are treated as two separate questions. There will be an option sometime in the future I believe whereby you are able to unlink a question meaning a question is essentially forked. The two forked questions will still be linked by the Relates_To relationship but changes in one fork will now not affect the other.
 



   
  

 

 