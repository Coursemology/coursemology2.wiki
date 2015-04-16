# EXP and Levels Framework
Experience Points (abbreviated as 'EXP Points', or simply 'EXP') is key to Coursemology's gamification. Users gain EXP by completing assignments, surveys etc. and level up to vie for the top spot on the leaderboard.

***

## TODO / Development

- Need to customise EXP reason. Technical possibility?
- For un-submission, better to store a status rather than a 'nil' status?
- Use acts_as gem? It does delegation automatically.

EXP-related Development Plan:

```
#  Awaiting PR merge
Basic Course::Level model #174
Basic Course::ExpRecords model #173
    Implement course_user #exp_points #175
Basic Course::LessonPlanItem model #167
    Implement acts_as_lesson_plan_item #176

# TODO
Implement acts_as_exp_record
Implement course_user #level
Implement Course.exp_sources

Implement .reason
Levels View
Manual EXP interface
EXP History
EXP Chronology

Get Levels to trigger notifications (wait for notifications to be merged)
Implement .duplicate() method (after duplication module merged)
Implement convert_to_manual_exp (whenever the need arises)
```

*****

## TL;DR: API
This section describes how to implement a module that awards EXP.

Declare decorators as follows:

```ruby
class Assessment::Assessment
  acts_as_lesson_plan_item
end

class Assessment::Training
  is_a :assessment, class: Assessment::Assessment # Multiple table inheritance
end

class Assessment::Submission
  acts_as_exp_record
  
  # define phrasing for exp award
  def exp_reason
    "EXP Points for the completion of #{title}"
  end
end
```
Sample Execution:

```ruby
@training = Assessment::Training.new
@training.base_exp = 200
@training.time_bonus_exp = 100
@training.extra_bonus_exp = 0
@training.start_time = Time.now
@training.bonus_cutoff_time = 7.days.from_now
@training.end_time = 20.days.from_now
puts @training.total_exp # => 300
lesson_plan_entry = @training.acting_as # => #<Course::LessonPlanItem>
lesson_plan_entry.specific # => #<Assessment::Training>

@training_submission = Assessment::Submission.new
@parent = @training_submission.assessment
@training_submission.exp_awarded = @parent.base_exp
if Time.now > @parent.bonus_cutoff_time
  @training_submission.exp_awarded += @parent.time_bonus_exp
end

puts @training_submission.exp_record.reason  
# => EXP for completion of "Training 7: Trigonometry"
puts @training_submission.exp_reason # alias

# manual EXP
manual_exp = Course::ExpRecord.new()
manual_exp.reason = 'You did well!'
manual_exp.exp_awarded = 500
manual_exp.course_user = @course_user
# TODO  set awarder
manual_exp.save
```



- Alternative naming considered: has_exp_awardable, has_awardable_exp, has_gainable_exp, has_exp_reward, acts_as_rewardable
- Specialised decorator not necessary for LessonPlanItem yet.

`acts_as_lesson_plan_item` adds the following EXP-related properties / methods

```ruby
base_exp
time_bonus_exp
extra_bonus_exp
time_bonus_cutoff

total_exp()

exp_source # alias to 'specific', returns the Course::LessonPlanItem object
```
- Changes will be logged onSave.


`acts_as_exp_record` adds the following  properties / methods

```ruby
exp_awarded

exp_record # returns the Course::ExpRecord object
exp_reason()

revoke_exp() # simply zeros the exp.
awarded?() # true if exp_awarded is not nil
convert_to_manual_exp() # in case of deletion.
```

- modification of exp_awarded triggers recalculation of `course_user`'s level, and consequently his/her EXP. Notification to be push on level up.
- Changes will be logged onSave.


`Course::LessonPlanItem` instances have the following instance methods

```ruby
source_item()
# Usual accessors
```

`Course::ExpRecord` instances have the following instance methods

```ruby
source_item()
exp_awarded
reason
new(string reason, int exp) # use case - manual EXP
# Usual accessors
```
- We try to expose as little as possible.


	
************************************
## Models

The module is designed for these projected use cases which have cropped up in Coursemology v1. Possibles components of Coursemology that may award EXP to users:

- Assessments -- EXP awarded upon completion of Missions and Trainings
- Surveys -- EXP awarded upon completion of Survey
- LessonPlan -- Students are awarded EXP for attending class
- Forum -- Students are awarded EXP actively participating in forum discussions
- Manual EXP (see below)

The ER diagram is as follows:

- (See v2 Architecture slides.)


Notes on Schema

- **Terminology.** Assessments and Surveys etc follow an abstraction occurrence pattern. For example, a Survey is an abstraction and contains only questions, while the occurrence is a Survey *Submission* , which is a submission by a respondent with his / her answers. We shall call the Survey an *EXP Source*, while its corresponding submission an *EXP Record*.

- To avoid cyclic dependencies, there is no direct link between the tables; `Course::ExpRecords` is independent of `Course::LessonPlanItem`. 


************************************

## Use Cases and Design Decisions

#### EXP Chronology
The EXP Chronology is a view that details all the possible sources of EXP and calculates a cumulative total so that the course instructors can easily set Levels.

```ruby
@course.exp_sources.each { |x| puts x.total_exp }
```

#### EXP History
Users are allowed to manually adjust EXP records on a course-student's EXP History page. 

```ruby
@course_user.exp_records.each do
  puts x.reason
  puts x.exp_awarded
end
```

#### Bonus EXP

To encourage student to complete assignments and tasks in a timely manner, some modules should be able to award "bonus EXP". For example, missions, training and surveys. Additionally, courses like NUS's CS2020 prefer an extra "bonus EXP" that is semantically different from the time-based bonus and base EXP. The final decision was to have EXP Sources have three columns to record EXP -- one for the regular/base EXP, one for time bonus EXP and one for extra bonus EXP. EXP Records would only have one column for EXP.

A proposed alternative was to have base and bonus EXPs as separate EXP Sources rows. This design anticipates the possible situation where there might be more than three components to the total EXP and eschews the unnecessary field for EXP-awarding modules that do not award all three EXP types. However, it was abandoned because the resulting architecture would be overly complicated for the foreseeable use cases. The chosen design is easy to understand and consequently easy to modify should the need to accommodate more EXP components arise.

We do not differentiate base and bonus EXPs for EXP Records as there is not strong case to do so.


#### Why not have an independent ExpSources model?
In Coursemology v1, the bonus cut-off time was stored with the bonus EXP. For v2, we are intending to store the open and close times with the Lesson Plan module.
	
It was originally proposed that details of EXP sources should be stored in a table by itself. On 10 April 2015, it was decided that these details should be stored together with the start and end dates in `Course::LessonPlanItem`. This was because the bonus EXP was implicitly coupled with the cutoff date and the original proposal gave rise to a dilemma on where to store this bonus EXP cutoff date:

1. Store it with bonus EXP in the EXP Sources table, since they were implicitly coupled.
2. Store it in Lesson Plan alongside open/close timings, since we would like to centralise the timings there.
3. Store it as an attribute of trainings or other modules that used a bonus EXP, since it would not apply to all modules.

In whichever of this cases, to generate the EXP Chronology, a join between 

- LessonPlan table (for its assessment start date)
- (polymorphic) ExpSourceItem (e.g. Assessment; for title etc) table, and 
- ExpSource table

would be impossible since both the LessonPlan-ExpSourceItem and ExpSource-ExpSourceItem relationships would be polymorphic. This leads to a n+1 query problem.

It was finally decided that the nature of EXP and the Dates were similar in that, in order to avoid complicated meta-programming, we would like to both:

- Centrally list the items that should appear in the Lesson Plan, and
- Centrally list the items that potentially award EXP, for easy generation of the EXP Chronology

#### Non-EXP-awarding Lesson Plan Items

- These items will be initialised to 0 (zero) for EXP related entries. This is to mitigate errors resulting from arithmetic operations on `nil`.
- This renders these items indistinguishable EXP-awarding items that have their EXP entries set to zero. The semantics here is subtle.
- Should there be a use case to distinguish them within the `LessonPlanItem` model, a `nil` could be used for items which we do not intend to award EXP.


#### Manually Awarded EXP

As EXP are either linked to an EXP source, or awarded 'manually' without reference to an item that `acts_as_lesson_plan_item` (i.e. there is no third possibility), it was decided that the EXP Records table should have a column `reason` which states the reason why the EXP was awarded, instead of having it in a separate table. Either the `reason` column or both the `source_type` and `source_id` columns will be empty, but not both or neither.

#### Negative / Extra EXP

There is a possibility that we might want to award demerit EXP, for example, in the case of plagiarism. Likewise, it is reasonable that we might want to award more EXP than the standard total EXP to reward special effort. It will be the responsibility of individual modules validate / restrict the EXP awardable range. If the user awards an atypical value, s/he should be prompted to confirm.

#### Skills Tree Tagging

Assignments might be tagged with one or more topics/skills. The tagging view show the proportion of EXP attained out of the total attainable for that topic.

```ruby
trigo_assignemnts = @course.assessments.by_topic('trigonometry')
trigo_total = trigo_assignemnts.map(&:total_exp).inject(:+)

@course_user.submissions.by_topic('trigonometry').filter_by_status(:submitted)
student_trigo_total = student_trigo_submissions.map(&:exp_awarded).inject(:+)

student_trigo_completion_percent = 100 * student_trigo_total / trigo_total
```

#### Un-submission / Deletion of Source Items

- Dilemma: students work hard to gain EXP and level up. This effort is negated if we retract EXP when the item that `acts_as_exp_record` is deleted. Furthermore, there might be a decrease in levels across the board. However, it is programatically simpler to delete the EXP record of the  deleted item.
- Suggestion. Do a `dependent: :destroy`, but write a function `convert_to_manual_exp` to leave the option of keeping the EXP available.

#### Student / Group EXP and level
Each time EXP Records for Course-User is modified, the Course-User's total EXP and Level is recalculated and cached:

```ruby
@course_user.exp_points()
@coures_user.level()
```

For pages like tutor summary, average EXP of a group is easily calculated.


#### Duplication Framework

- There is no obvious business case to duplicate `Course::ExpRecords` entries.
- All `Course::LessonPlanItem` entries should be duplicated if we are duplicating a whole course.
- There is no obvious business case to manually select `Course::LessonPlanItem` entries for duplication. The EXP source item should be available for (de)selection instead. `Course::LessonPlanItem` entries will be recursively duplicated as required.


#### Keeping Logs
To keep an audit trail, all changes to EXP Sources and Records will be logged. A gem will be used for this later on.

#### Reason / i18n

**Issue**

For each non-manual EXP Source class, we would like to specify a format for the exp_reason string, e.g.

```ruby
"EXP awarded for the completion of #{title}"
```
	
However, we also need to ensure that it is internationalisable. How do we go about storing this?



#### Why not use EXP transactions?
We considered using transactions, but we decided it was perhaps more error-prone.

************************************
************************************
# Level Model

Usage:

```ruby
@course_user.level # Level Number
# => 22
```
### Model Description

A list of `exp_threshold`s is maintained for each `Course`.

- Once a `course_user`'s EXP *equals* or exceeds an `exp_threshold`, s/he is considered to have crossed that threshold. A `course_user`'s level number is the total number of thresholds of the course crossed.
- `course_user`s start with 0 EXP. If a `course_user`'s EXP is less than or equal to 0, his/her Level is zero. It is enforced that `exp_threshold`s are strictly greater than 0, so that `course_user`s always start at Level 0.

### Design Decisions


#### Maintaining Integrity
These are other possible implementations:

1. We could store both the upper and lower bound of each level 
2. We could store the level number together with its threshold
	
The main challenge is to maintain data integrity and consistency:

- For (1), a total ordering is not always possible and validation has to be done to prevent overlapping ranges.
- For (2), assuming that only the upper bound of a level is stored, it is possible to, let's say, have Level 5 be 200 EXP and Level 6 pegged at 150 EXP. Again, validation has to be done to prevent this.

The current implementation was chosen for its simplicity. It was decided that we should should store only the level thresholds for these reasons:

- Storing only one bound ensures that we can always rank the levels.
- Not storing the level number with the threshold removes the need to ensure consistency between them. We can implicitly deduce the level number.
- There is no serious performance difference. In both the current implementation and (2) we have to iterate through the list to deduce the level of the `course_user`. For the "Edit Levels" view, we have to sort the rows in both cases also. Performance might be optimisable through caching.

To prevent confusion, the user's experience for "Edit Levels" view has to be well managed. Suggestions:

- Rigorous validation and informative feedback
- Animation / undo button
- Slider view

#### Naming Levels
There was a suggestion that a levels could have names. Since levels have an implicit ranking, names augment rather than replace level numberings. They can be added later as required.
