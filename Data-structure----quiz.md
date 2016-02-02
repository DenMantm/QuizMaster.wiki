<quiz>

 	<settings>
 		<name>string</name>
 		<qID>int or 'all'</qID>
 		<qNumber>int</qNumber>
 		<shuffleQuestion>boolen</shuffleQuestion>
 		<shuffleAnswers>boolen</shuffleAnswers>
 		<design>string</design>
 	</settings>
 	<question>
 		<text>string</text>
 		<picture>url</picture>
 		<answer status="right/wrong">string</answer>
 		<answer status="right/wrong">string</answer>
 	</question>
</quiz>

### settings:
*name* - user friendly quiz name.

*qID* - quiz ID used to link users against their quizzes.

*qNumber* - will set a number of questions displayed to the user if string "all" all available questions will be presented to the user.

*shuffleQuestion* -this setting is only available if `qNumber ="all"` and will decide if questions will be displayed in random order if setting is true or in order of appearing in db if false.

_shuffleAnswers_ - this will decide if the answers will appear in random order or not (if true user must be worn to avoid answers like "all above" or "none of the above")

### Question:
*text* - an actual text of question (must be populated)

_picture_ - an optional url to the picture can appear zero or more times in question if present pictures will be displayed under the question's text

_answer_ - one of the answers to the question it's attribute status will point if the answer is right or not. Each question needs at least one `status="right"` if more than one is present question answers should be presented as check boxes as opposite to radio buttons.
