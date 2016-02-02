```javascript
var mongoose = require('mongoose');
var Schema = mongose.Schema;

var subQuestions = {
	questionText: String,
        picture: String,
        answers: [subAnswers]
	};
	
var subAnswers = {
    answer: String,
    correct: Boolean
};

var quizSchema = new Schema({
    settings: {
        name: String,
        qID: Number,
        description: String,
        qNumber: Number,
        shuffleQuestion: Boolean,
        shuffleAnswers: Boolean,
        design: String,
		questions = [subQuestions]
    }
});
```

### settings:
*name* - user friendly quiz name.

*qID* - quiz ID used to link users against their quizzes.

*qNumber* - will set a number of questions displayed to the user if string "all" all available questions will be presented to the user.

*shuffleQuestion* -this setting is only available if `qNumber ="all"` and will decide if questions will be displayed in random order if setting is true or in order of appearing in db if false.

_shuffleAnswers_ - this will decide if the answers will appear in random order or not (if true user must be worn to avoid answers like "all above" or "none of the above")

### Question:
*questionText* - an actual text of question (must be populated)

_picture_ - an optional url to the picture can appear zero or more times in question if present pictures will be displayed under the question's text

_answers_ - list of answer / correct items were an answer is a text of the answer and correct is Boolean sating rather this answer should be considered as correct one. Each question needs at least one `correct=true`, however if more than one of these is present for question, an answers should be presented as check boxes as opposite to radio buttons.
