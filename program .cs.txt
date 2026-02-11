using System;

class QuizGame
{
    static void Main()
    {
        Console.WriteLine("");
        Console.WriteLine("          WELCOME TO THE QUIZ GAME               ");
        Console.WriteLine("");
        Console.WriteLine("Instructions:");
        Console.WriteLine("1. There are 6 categories.");
        Console.WriteLine("2. Each category contains Different number of questions.");
        Console.WriteLine("3. You have a total of 6 wrong attempts.");
        Console.WriteLine("4. If you get more than 6 wrong answers, you are disqualified.");
        Console.WriteLine("5. Choose the correct option (1, 2, 3, or 4).");
        Console.WriteLine("\n");

        string[] categories =
        { "Pakistan Studies", "History", "Biology", "Physics", "English", "MUST University" };
        int totalScore = 0;
        int wrongAnswers = 0;

        for (int c = 0; c < categories.Length; c++)
        {
            Console.WriteLine("\n==================================================");
            Console.WriteLine("                  " + categories[c]);
            Console.WriteLine("==================================================");

            string[,] questions;

            if (c == 0)
                // Pakistan Studies
            {
                questions = new string[,]
                {
                    { "Capital of Pakistan?", "Lahore", "Karachi", "Islamabad", "Gilgit", "3" },
                    { "Independence Year?", "1945", "1947", "1950", "1965", "2" },
                    { "National Language?", "English", "Punjabi", "Urdu", "Sindhi", "3" },
                    { "National Animal?", "Lion", "Tiger", "Markhor", "Elephant", "3" },
                    { "Largest Province by Area?", "Punjab", "Sindh", "Balochistan", "KPK", "3" },
                    { "National Poet?", "Iqbal", "Hafeez", "Faiz", "Faraz", "1" },
                    { "Pakistan's Currency?", "Rupee", "Dollar", "Dinar", "Taka", "1" },
                    { "First Governor General?", "Jinnah", "Bhutto", "Ayub", "Liaquat", "1" },
                    { "Mini Pakistan?", "Islamabad", "Karachi", "Lahore", "Quetta", "2" },
                    { "Highest Mountain?", "K2", "Nanga Parbat", "Rakaposhi", "Gasherbrum", "1" }
                };
            }
            else if
                (c == 1) 
                // History
            {
                questions = new string[,]
                {
                    { "Who discovered America?", "Columbus", "Newton", "Einstein", "Galileo", "1" },
                    { "First World War Start Year?", "1910", "1914", "1920", "1939", "2" },
                    { "Founder of Mughal Empire?", "Babur", "Akbar", "Aurangzeb", "Shah Jahan", "1" },
                    { "Who was Napoleon?", "German King", "French Leader", "British PM", "Russian Czar", "2" },
                    { "Who built the Taj Mahal?", "Akbar", "Shah Jahan", "Aurangzeb", "Humayun", "2" },
                    { "First US President?", "Lincoln", "Washington", "Roosevelt", "Jefferson", "2" },
                    { "When was UN formed?", "1918", "1945", "1950", "1960", "2" },
                    { "Who invented the telephone?", "Edison", "Bell", "Tesla", "Newton", "2" },
                    { "Largest empire in history?", "Mughal", "Roman", "British", "Ottoman", "3" },
                    { "Who was Karl Marx?", "Scientist", "Economist", "Philosopher", "Poet", "3" }
                };
            }
            else if
                
                (c == 2) 
                // Biology
            {
                questions = new string[,]
                
                {
                    { "Unit of life?", "Cell", "Tissue", "Organ", "Atom", "1" },
                    { "DNA stands for?", "Deoxyribonucleic Acid", "Dinucleotide Acid", "Diphosphate Acid", "None", "1" },
                    { "Largest organ in body?", "Brain", "Heart", "Skin", "Liver", "3" },
                    { "Blood type universal donor?", "A", "B", "O", "AB", "3" },
                    { "Smallest bone in body?", "Femur", "Tibia", "Stapes", "Ulna", "3" },
                    { "Photosynthesis occurs in?", "Mitochondria", "Chloroplast", "Ribosome", "Nucleus", "2" },
                    { "Which organ pumps blood?", "Brain", "Liver", "Heart", "Kidney", "3" },
                    { "Which vitamin from Sunlight?", "A", "B", "C", "D", "4" },
                    { "Oxygen carrying protein?", "Hemoglobin", "Insulin", "Keratin", "Albumin", "1" },
                    { "Vertebrates have?", "Backbone", "Gills", "Wings", "None", "1" }
                };
            }
            else if
                (c == 3) 
                // Physics
            {
                questions = new string[,] {
                    { "Speed of light?", "3x10^8 m/s", "3x10^6 m/s", "1.5x10^8 m/s", "3x10^9 m/s", "1" },
                    { "Newton's First Law is about?", "Energy", "Gravity", "Inertia", "Momentum", "3" },
                    { "SI unit of force?", "Newton", "Joule", "Watt", "Pascal", "1" },
                    { "What is the charge of an electron?", "+1", "-1", "0", "+2", "2" },
                    { "Acceleration due to gravity?", "8.9 m/s²", "10 m/s²", "9.8 m/s²", "7.5 m/s²", "3" }
                };
            }
            else if
                (c == 4) 
                // English
            {
                questions = new string[,]
                {
                    { "Synonym of 'Happy'?", "Sad", "Joyful", "Angry", "Silent", "2" },
                    { "Opposite of 'Brave'?", "Courageous", "Fearless", "Coward", "Heroic", "3" },
                    { "What is a noun?", "Action word", "Describes a verb", "Name of person, place, or thing", "Joining word", "3" },
                    { "Plural of 'Child'?", "Childs", "Children", "Childes", "Childen", "2" },
                    { "Word for a group of wolves?", "Herd", "Pack", "Swarm", "Flock", "2" }
                };
            }
            else 
                // MUST University
            {
                questions = new string[,] {
                    { "What does MUST stand for?", "Mirpur University of Science & Technology", "Multan University of Science & Technology", "Mianwali University of Science & Technology", "Murree University of Science & Technology", "1" },
                    { "Which department is most popular?", "Computer Science", "Physics", "Economics", "Mathematics", "1" },
                    { "Where is MUST located?", "Karachi", "Islamabad", "Mirpur", "Lahore", "3" },
                    { "Which of these is a subject in Software Engineering?", "Botany", "Operating Systems", "Chemistry", "History", "2" },
                    { "Who is the Chancellor of MUST?", "Governor", "Vice-Chancellor", "Principal", "HOD", "1" }
                };
            }

            // Running the Quiz
            int score = 0;
            for (int i = 0; i < questions.GetLength(0);
                i++)
            {
                Console.WriteLine("\n" + questions[i, 0]);
                for 
                    (int j = 1; j <= 4;
                    j++)
                    Console.WriteLine(j + ". " + questions[i, j]);

                Console.Write("Your answer (1-4): ");
                string userAnswer = Console.ReadLine();

                if
                    (userAnswer == questions[i, 5])
                    score++;
                else
                    wrongAnswers++;

                if
                    
                    (wrongAnswers > 6)
                { Console.WriteLine("\nYOU ARE DISQUALIFIED!"); 
                    return;
                    
                       
                }
            }

            totalScore += score;
        }

        Console.WriteLine("\nFinal Score: " + totalScore + "/45"); 
            
        Console.ReadKey();
    }
}
