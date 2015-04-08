# EXP and Levels Framework
Experience Points (abbreviated as 'EXP Points', or simply 'EXP') is key to Coursemology's gamification. Users gain EXP by completing assignments, surveys etc. and level up to vie for the top spot on the leaderboard.

***

## TODO
- EXP Chronology. Verify that we do not want an Course ID in the table.
- Confirm SOP for deleted assessments. convert_to_manual_exp by option, and keep Dependent Destroy?
- Bonus Cut-off times vis-a-vis lesson plan.

- Manual EXP okay to just use .new?
- Verify is_deleted column in Logs. How to log deletions?
- `has_awardable_exp` vs `has_exp_awardable`
 
- Need to customise EXP reason. Technical possibility?
- `get_exp_for` naming

EXP-related Development Plan:

```
Basic EXP model + basic methods
Implement decorator + basic methods
Implement course_user .exp & .level
Implement Logging
Get Levels to trigger notifications
Manual EXP interface
EXP History
EXP Chronology (after Lesson Plan)
```

*****

## TL;DR: API
This section describes how to implement a module that awards EXP.

Declare decorators as follows:

```ruby
class Assessment::Assessment
  acts_as_exp_source
end

class Assessment::Training
  is_a :assessment, class: Assessment::Assessment # Multiple table inheritance
end

class Assessment::Submission
  has_exp_awardable
  
  # define phrasing for exp award
  def exp_reason
    "EXP Points for the completion of #{title}"
  end
end
```

- Alternative naming
	- has_awardable_exp, has_gainable_exp, has_exp_reward, acts_as_rewardable

`acts_as_exp_source` adds the following properties / methods

```ruby
regular_exp
bonus_exp
total_exp()
set_regular_exp(int)
set_bonus_exp(int)
regular_exp=(int) # alias
bonus_exp=(int) # alias
exp_source # returns the Course::ExpSource object
```
- Changes will be logged.


`has_exp_awardable` adds the following  properties / methods

```ruby
exp_awarded
award_exp(int)
exp_awarded=(int) # alias
revoke_exp()
exp_record # returns the Course::ExpRecord object
exp_reason()

awarded?() # true if exp_awarded is not nil
convert_to_manual_exp() # in case of deletion.
```

- Awarding EXP triggers recalculation of `course_user`'s level, and consequently his/her EXP. It will also be logged. Notification to be push on level up.

`Course::ExpSource` instances have the following instance methods

```ruby
source_item()
# Usual accessors
```

`Course::ExpRecord` instances have the following instance methods

```ruby
source_item()
award_exp(int) # use case - EXP history
exp_awarded=(int) # alias
set_reason(string) # use case - manual EXP, EXP history
reason=(string) #alias
new(string reason, int exp) # use case - manual EXP
# Usual accessors
```
- We try to expose as little as possible.


`Course::ExpRecord` class has the following methods:

```ruby
get_exp_for(CourseUser)
```

Sample Execution:

```ruby
@training = Assessment::Training.new
@training.set_regular_exp(200)
@training.set_bonus_exp(100)
puts @training.regular_exp # 200
puts @training.bonus_exp # 100
@training.regular_exp = 300 # alias
@training.bonus_exp = 300 # alias

@training_submission = Assessment::Submission.new
puts @training_submission.exp_awarded # nil
@training_submission.award_exp(250)
puts @training_submission.exp_awarded # 250
@training_submission.revoke_exp() # unsubmit training
puts @training_submission.exp_awarded # nil
@training_submission.exp_awarded = 0 # alias

puts @training_submission.exp_record.reason  # EXP for completion of "Training 7: Trigonometry"
puts @training_submission.exp_reason # alias
```

	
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

- `Course::ExpSource` functions as no more than a centralised place to store EXP-related fields. It has very little logic and follows the decorator design pattern to augment items that `act_as_exp_sources`
- `Course::ExpRecords` is really independent of `Course::ExpSource`. To avoid cyclic dependencies, there is no direct link between the tables.


************************************

## Use Cases and Design Decisions


#### Bonus EXP

To encourage student to complete assignments and tasks in a timely manner, some modules should be able to award "bonus EXP". For example, missions, training and surveys. The final decision was to have EXP Sources have two columns to record EXP -- one for regular EXP and one for bonus EXP. EXP Records would only have one column for EXP.

A proposed alternative was to have regular and bonus EXP as separate EXP Records. This design anticipates the possible situation where there might be more than two components to the total EXP and eschews the unnecessary field for EXP-awarding modules that do not award bonus EXP. However, it was abandoned because the resulting architecture would be overly complicated for the foreseeable use cases. The chosen design is easy to understand and consequently easy to modify should the need to accommodate more EXP components arise.

We do not differentiate regular and bonus EXP for EXP Records as there is not strong case to do so.


#### Bonus Cut-off Date/Time
In Coursemology v1, the bonus cut-off time was stored with the bonus EXP. For v2, we are intending to store the open and close times with the Lesson Plan module.


(Proposal) 

It is tempting to use 'close' time field in the lesson plan to store the bonus cutoff time since the critical use of bonus EXP is to do time-based EXP awarding for auto graded assignments, and trainings do not have a closing time. However, the 'close' time of a item is semantically different from its 'bonus cutoff' time. One possible place we might run into trouble is the Contest Voting Surveys where we want to limit the voting period, but also incentivise voters to vote early.

There are a few options:

1. Store it with bonus EXP
2. Add 'bonus cutoff' column to Lesson Plan alongside open/close timings
3. Store it as an attribute of trainings.

I suggest 1. Open for debate please.


#### Manually Awarded EXP

As EXP are either linked to an EXP source, or awarded 'manually' without reference to an item that `has_exp_awardable` (i.e. no third possibility), it was decided that the EXP Records table should have a column `reason` which states the reason why the EXP was awarded, instead of having it in a separate table. Either one of the `reason` column or the `source_type` and `source_id` columns will be empty.

```ruby
reason_str = 'You did well!'
manual_exp = Course::ExpRecord.new(reason: reason_str, exp: 400)
manual_exp.save

manual_exp.set_reason('Actually, I just felt good (:')
manual_exp.award_exp(500)
```

#### Negative / Extra EXP

There is a possibility that we might want to award demerit EXP, for example, in the case of plagiarism. Likewise, it is reasonable that we might want to award more EXP than the standard total EXP to reward special effort. It will be the responsibility of individual modules validate / restrict the EXP awardable range. If the user awards an atypical value, s/he should be prompted to confirm.

#### Skills Tree Tagging

Assignments might be tagged with one or more topics/skills. The tagging view show the proportion of EXP attained out of the total attainable for that topic.

```ruby
trigo_assignemnts = @course.assessment.by_topic('trigonometry')
trigo_allocated_scores = trigo_assignemnts.map { |x| x.total_exp }
trigo_total = trigo_allocated_scores.inject(:+)

student_trigo_submissions = @course_user.submissions.by_topic('trigonometry').filter_by_status(:submitted)
student_trigo_scores = student_trigo_submissions.map { |x| x.exp_awarded }
student_trigo_total = student_trigo_scores.inject(:+)

student_trigo_completion_percent = 100 * student_trigo_total / trigo_total
```

#### Un-submission / Deletion of Source Items

- Once a item that `has_exp_awardable` is created, its Course::ExpRecord is created with `awarded_exp` assigned as `nil`. A numerical value is assigned only upon grading. This preserves program integrity as the error more like to happen will be a value mis-assignment rather than a missing object.
- When a mission is unsubmitted, reset `awarded_exp` to `nil`.
- Dilemma: students work hard to gain EXP and level up. This effort is negated if we retract EXP when the item that `has_exp_awardable` is deleted. Furthermore, there might be a decrease in levels across the board. However, it is programatically simpler to delete the EXP record of the  deleted item.
- Suggestion. Do a dependent: :destroy, but write a function `convert_to_manual_exp`

#### Student / Group EXP and level
Each time EXP Records for Course-User is modified, the Course-User's total EXP and Level is recalculated and cached:

```ruby
class CourseUser
  def exp
    Course::ExpRecords.get_exp_for(self)
  end
end

@course_user.exp()
@coures_user.level()
```

For pages like tutor summary, average EXP of a group is easily calculated.

#### EXP Chronology
The EXP Chronology is a view that details all the possible sources of EXP and calculates a cumulative total so that the course instructors can easily set Levels.

```ruby
course_exp_sources = Course::ExpSource.select { |x| x.source_item.owner_course == @course }
course_exp_sources.each { |x| puts x.total_exp }
```

#### EXP History
Users are allowed to manually adjust EXP records on a course-student's EXP History page. 

```ruby
Course::ExpRecord.filter_by(@course_user).each do |x|
  puts x.reason
  puts x.exp_awarded  
end
```

#### Keeping Logs
To keep an audit trail, all changes to EXP Sources and Records are logged in the Course::ExpSourceLogs and Course::ExpRecordLogs tables.


#### Why not use EXP transactions?
This option was considered, but we decided it was perhaps more error-prone.

************************************

## Level Model