Refer to v2 Architecture slides for more specs and other goodies.

# API

```ruby
class Assessment::Assessment
  acts_as_lesson_plan_item
end
```
# Description

This module handles information related to the lesson plan and EXP Sources. For its role as a EXP Source handler, see the wiki on *EXP Points and Levels*.

# Notes

- There are currently no foreseeable items that are EXP sources, but should not appear in the lesson plan. Otherwise, the case for tracking EXP Sources together with Lesson Plan items would be weakened.


# Features & Design Decisions

### Duplication
- 
