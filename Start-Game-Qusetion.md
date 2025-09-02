# Start-Game-Qusetion
A math quiz game in C++ that includes addition, division, multiplication, subtraction, or mixed, with three difficulty levels: easy, medium, hard, and mixed.



#include <iostream>   // Include iostream for input/output operations.

using namespace std;

enum enQuestionsLevel { EasyLevel = 1 ,MedLevel = 2 ,HardLevel = 3, Mix = 4};
enum enQperationType { Add = 1 , Sub = 2, Mult = 3 , Div = 4 , MixOp = 5 };

int RandomNumber(int From, int To)
{
	// Calculate a random number using the modulus operator.
	// rand() % (To - From + 1) produces a value between 0 and (To - From).
	// Adding From shifts the value into the range [From, To].
	int randNum = rand() % (To - From + 1) + From;
	return randNum;  // Return the generated random number.
}

struct stQuestion
{
	int Number1 = 0;
	int Number2 = 0;
	enQperationType OperationType;
	enQuestionsLevel QuestionsLevel;
	int CorrectAnswer = 0;
	int PlayerAnswer = 0;
	bool AnswerResult = false;

}; 

struct stQuizz
{
	stQuestion QuestionList[100];
	short NumberOfQuestions;
	enQuestionsLevel QuestionsLevel;
	enQperationType OpType;
	short NumberOfWrongAnswers = 0;
	short MumberoFRightAnswers = 0;
	bool isPass = false;

};

short ReadHowManyQuestions()
{
	short NumberOfQuestions;
	do {
		cout << "How Many Questions do you want to answer ? ";
		cin >> NumberOfQuestions;
	} while (NumberOfQuestions<1|| NumberOfQuestions>10);
	return NumberOfQuestions;
}

enQuestionsLevel ReadQuestionsLevel()
{
	short QuestionLeveL;
	do {
		cout << "Enter Question Level [1] Easy ,[2] Med , [3] Hard , [4] Mix ?";
		cin >> QuestionLeveL;
	} while (QuestionLeveL<1|| QuestionLeveL>4);
	return (enQuestionsLevel)QuestionLeveL;
}

enQperationType ReadOpType()
{
	short OpType;
	do {
		cout << "Enter Operation Type [1] Add , [2] Sub , [3] Mul , [4] Div , [5] Mix ?";
		cin >> OpType;
	} while (OpType < 1 || OpType>5);
	return(enQperationType)OpType;
}

enQperationType GetRandomOperationType()
{
	int Op = RandomNumber(1, 4);
	return(enQperationType)Op;
}

int SimpleCalculator(int Number1, int Number2, enQperationType OpType)
{
	switch (OpType)
	{
	case enQperationType::Add:
		return Number1 + Number2;
	case enQperationType::Sub:
		return Number1 - Number2;
	case enQperationType::Mult:
		return Number1 * Number2;
	case enQperationType::Div:
		return Number1 / Number2;

	default:
		return Number1 + Number2;
	}
}

stQuestion GenerateQuestion(enQuestionsLevel QuestionsLevel, enQperationType OpType)
{
	stQuestion Question;

	if (QuestionsLevel == enQuestionsLevel::Mix)
	{
		QuestionsLevel = (enQuestionsLevel)RandomNumber(1, 3);
	}

	if (OpType == enQperationType::MixOp)
	{
		OpType = GetRandomOperationType();
	}
	Question.OperationType = OpType;

	switch (QuestionsLevel)
	{
	case enQuestionsLevel::EasyLevel:
		Question.Number1 = RandomNumber(1, 10);
		Question.Number2 = RandomNumber(1 , 10);
		
		Question.CorrectAnswer = SimpleCalculator(Question.Number1, Question.Number2, Question.OperationType);
		Question.QuestionsLevel = QuestionsLevel;
	return Question;
	case enQuestionsLevel::MedLevel:
		Question.Number1 = RandomNumber(10, 50);
		Question.Number2 = RandomNumber(10, 50);
		Question.CorrectAnswer = SimpleCalculator(Question.Number1, Question.Number2, Question.OperationType);
		Question.QuestionsLevel = QuestionsLevel;
	return  Question;
	case enQuestionsLevel::HardLevel:
		Question.Number1 = RandomNumber(50, 100);
		Question.Number2 = RandomNumber(50, 100);
		Question.CorrectAnswer = SimpleCalculator(Question.Number1, Question.Number2, Question.OperationType);
		Question.QuestionsLevel = QuestionsLevel;
	return  Question;
	}
	return Question;

}

string GetQuestionLevelText(enQuestionsLevel QuestionLevel)
{
	string arrQuestionLevelText[4] = { "Easy","Med","Hard","Mix" };
	return arrQuestionLevelText[QuestionLevel - 1];
}

void GenerateQuizzQuestions(stQuizz& Quizz)
{
	for (short Qusetion = 0; Qusetion < Quizz.NumberOfQuestions; Qusetion++)
	{
		Quizz.QuestionList[Qusetion] = GenerateQuestion(Quizz.QuestionsLevel, Quizz.OpType);
	}
}

string GetOpTypeSymbol(enQperationType OpType)
{
	switch (OpType)
	{
	case enQperationType::Add:
		return "+";
	case enQperationType::Sub:
		return "-";
	case enQperationType::Mult:
		return "x";
	case enQperationType::Div:
		return "/";
	default:
		return "Mix";
	}
}



void PrintTheQuestion(stQuizz& Quizz,short QuestionNumber)
{
	cout << "\n";
	cout << "Question [" << QuestionNumber + 1 << "/" << Quizz.NumberOfQuestions << "] \n\n";
	cout << Quizz.QuestionList[QuestionNumber].Number1 << endl;
	cout << Quizz.QuestionList[QuestionNumber].Number2 << endl;
	cout << GetOpTypeSymbol(Quizz.QuestionList[QuestionNumber].OperationType);
	cout << "\n__________" << endl;

}

int ReadQuestionAnswer()
{
	int Answer = 0;
	cin >> Answer;
	return Answer;
}

void SetScreenColor(bool Right)
{
	if (Right)
		system("color 2F"); // Green for correct answers.
	else
	{
		system("color 4F"); // Red for incorrect answers.
		cout << "\a"; // Plays an alert sound.
	}
}

void CorrectTheQuestionAnswer(stQuizz& Quizz, short QuestionNumber)
{
	if (Quizz.QuestionList[QuestionNumber].PlayerAnswer!=Quizz.QuestionList[QuestionNumber].CorrectAnswer)
	{
		Quizz.QuestionList[QuestionNumber].AnswerResult = false; 
		Quizz.NumberOfWrongAnswers++;
		cout << "Worng Answer :-( \n";
		cout << "the right answer is : ";
		cout << Quizz.QuestionList[QuestionNumber].CorrectAnswer<<"\n";

	}
	else
	{
		Quizz.QuestionList[QuestionNumber].AnswerResult = true;
		Quizz.MumberoFRightAnswers++;

		cout << "Right Answer :-) \n";
	}
	cout << endl;
	
	SetScreenColor(Quizz.QuestionList[QuestionNumber].AnswerResult);
}

void AskAndCorrectQuestionLionListAnswers(stQuizz& Quizz)
{
	for (short QuestionNumber = 0; QuestionNumber < Quizz.NumberOfQuestions; QuestionNumber++)
	{
		PrintTheQuestion(Quizz, QuestionNumber);
		Quizz.QuestionList[QuestionNumber].PlayerAnswer = ReadQuestionAnswer();
		CorrectTheQuestionAnswer(Quizz, QuestionNumber);
	}
	Quizz.isPass = (Quizz.MumberoFRightAnswers >= Quizz.NumberOfWrongAnswers);
}

string GetFinalResultsText(bool Pass)
{
	if (Pass)
		return "PASS :-)";
	else
		return "Fail :-(";
}

void PrintQuizzResults(stQuizz Quizz)
{
	cout << "\n";
	cout << "_______________________\n\n";
	cout << "Final Resutls is " << GetFinalResultsText(Quizz.isPass);
	cout << "_______________________\n\n";
	cout << "Number of Questions : " << Quizz.NumberOfQuestions << endl;
	cout << "Questions Level     : " << GetQuestionLevelText(Quizz.QuestionsLevel) << endl;
	cout << "OpType               : " << GetOpTypeSymbol(Quizz.OpType) << endl;
	cout << "Number of Right Answers : " << Quizz.MumberoFRightAnswers << endl;
	cout << "Number of Wrong Answers : " << Quizz.NumberOfWrongAnswers << endl;
	cout << "___________________________________________\n";
}

void PlayMathGame()
{
	stQuizz Quizz;
	Quizz.NumberOfQuestions = ReadHowManyQuestions();
	Quizz.QuestionsLevel = ReadQuestionsLevel();
	Quizz.OpType = ReadOpType();

	GenerateQuizzQuestions(Quizz);

	AskAndCorrectQuestionLionListAnswers(Quizz);

	PrintQuizzResults(Quizz);
	
}
