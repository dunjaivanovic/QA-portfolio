**BASIC LEVEL:**

1. Print the first name, last name, and patronus of all characters who have a patronus and it is known.  
    SELECT fname, lname, patronus  
    FROM characters  
    WHERE NOT patronus \= 'Unknown' AND patronus IS NOT NULL

2. Print the last names of characters whose last name ends with the letter 'e'.  
    SELECT lname  
    FROM characters  
    WHERE lname LIKE ‘%e’;

3. Calculate the total age of all characters and display it on the screen.  
    SELECT sum(age)  
    FROM characters;

4. Print the first name, last name, and age of characters ordered by descending age.  
    SELECT fname, lname, age  
    FROM characters  
    ORDER BY Age DESC

5. Print the first names and ages of characters whose age is between 50 and 100 years.  
    SELECT fname, age  
    FROM characters  
    WHERE age BETWEEN 50 AND 100;

6. Print the ages of all characters without duplicates.  
    SELECT DISTINCT age  
    FROM characters;

7. Print all information about characters whose faculty \= Gryffindor and whose age is over 30\.  
    SELECT \* FROM characters  
    WHERE faculty \= ‘Gryffindor’ AND age \> 30;

8. Print the names of the first three faculties in the table so that faculties are not repeated.  
    SELECT DISTINCT faculty  
    FROM characters  
    WHERE faculty IS NOT NULL  
    LIMIT 3;

9. Print the first names of characters whose name starts with 'N' and has 5 letters, or whose name starts with 'L'.  
    SELECT fname  
    FROM characters  
    WHERE fname LIKE ‘N\_\_\_\_’ OR fname LIKE ‘L%’;

10. Calculate the average age of all characters.  
     SELECT AVG (age)  
     FROM characters;

11. Delete the character with ID \= 11\.  
     DELETE FROM characters  
     WHERE char\_id=11;

12. Print the last names of all characters that contain the letter 'a'.  
     SELECT lname  
     FROM characters  
     WHERE lname like ‘%a%’;

13. Use an alias to temporarily rename the column fname to Half-Blood Prince for the real half-blood prince.  
     SELECT fname AS ‘Half-Blood Prince’  
     FROM characters  
     WHERE fname=’Severus’;

14. Print the id and names of all known patronuses in alphabetical order.  
     SELECT char\_id, patronus  
     FROM characters  
     WHERE NOT patronus \= ‘Unknown’ AND patronus IS NOT NULL  
     ORDER BY patronus ASC;

15. Use the IN operator to print the first and last names of characters whose last name is Crabbe, Granger, or Diggory.  
     SELECT fname, lastname  
     FROM characters  
     WHERE lname IN (‘Crabbe’, ‘Granger’, ‘Diggory’);

16. Print the minimum age of characters.  
     SELECT MIN(age)  
     FROM characters;

17. Use the UNION operator to print names from the characters table and book titles from the library table.  
     SELECT fname FROM characters  
     UNION  
     SELECT book\_name FROM library;

18. Use the HAVING operator to calculate the number of characters per faculty, leaving only those faculties where the number of students is greater than 1\.  
     SELECT faculty COUNT (*)*  
     *FROM characters*  
     *GROUP BY faculty*  
     *HAVING COUNT(*) \> 1;

---

**ADVANCED LEVEL:**

19. Print the first name, last name of characters, and the name of the book that belongs to them.  
     SELECT characters.fname, characters.lname, library.book\_name  
     FROM characters  
     INNER JOIN library ON characters.char\_id \= library.char\_id;

20. Print the first name, last name of characters, and the name of the book, regardless of whether they have books or not.  
     SELECT fname, lname, book\_name  
     FROM characters  
     LEFT JOIN library ON characters.char\_id=library.char\_id;

21. Print the book name and patronus name, regardless of whether the owner information is in the table or not.  
     SELECT library.book\_name, characters.patronus  
     FROM library  
     LEFT JOIN characters ON library.book\_id=characters.book\_id;

22. Print the first name, last name, age of characters and the name of the book that belongs to them, provided all book owners are older than 15 years.  
     SELECT characters.fname, characters.lname, characters.age, library.book\_name  
     FROM characters  
     LEFT JOIN library ON characters.char\_id=library.char\_id  
     WHERE characters.age \> 15;

23. Print the name of the character, book name, start date, and end date, provided that the character is younger than 15 years and their patronus is unknown.  
     SELECT characters.fname, library.book\_name, library.start\_date, library.end\_date  
     FROM characters  
     LEFT JOIN library ON characters.char\_id=library.char\_id  
     WHERE characters.age \<15 AND (characters.patronus IS NULL OR characters.patronus \= ‘Unkown’);

24. Use a nested query to count the number of books whose end\_date is later than Hermione’s end\_date.  
     SELECT COUNT(\*)  
     FROM library  
     WHERE end\_date \> (  
     SELECT end\_date  
     FROM library  
     LEFT JOIN characters ON characters.char\_id=library.char\_id  
     WHERE characters.fname \= ‘Hermione’);

25. Using a nested query, print the names of all patronuses whose owners are older than the character whose patronus is Unknown.  
     SELECT patronus  
     FROM characters  
     WHERE age \> (  
     SELECT age  
     FROM characters  
     WHERE patronus \= ‘Unknown’)  
     AND patronus IS NOT NULL AND patronus \!='Unknown';

