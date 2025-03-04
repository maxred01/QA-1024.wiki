1. Поиск элемента по тегу и классу:
   tagname.classname
   Например:
   div.header

2. Поиск элемента по ID:
   #id
   Например:
   #my_element

3. Поиск элемента по атрибуту:
   [attribute_name='attribute_value']
   Например:
   [name='username']

4. Поиск элемента по частичному совпадению атрибута:
   [attribute_name*='attribute_value']
   Например:
   [class*='header']

5. Поиск элемента по пути:
   parent_tagname > child_tagname
   Например:
   div > span

6. Поиск элемента по тексту:
   tagname:contains('text_value')
   Например:
   a:contains('Login')

7. Поиск первого элемента:
   tagname:first-of-type
   Например:
   div:first-of-type

8. Поиск последнего элемента:
   tagname:last-of-type
   Например:
   div:last-of-type

9. Поиск элемента по индексу:
   tagname:nth-of-type(index)
   Например:
   div:nth-of-type(2)

10. Поиск родительского элемента:
    child_tagname:parent
    Например:
    input:parent
    
11. Поиск следующего сестринского элемента:
    tagname + tagname
    Например:
    input + label

12. Поиск предыдущего сестринского элемента:
    tagname ~ tagname
    Например:
    input ~ button

13. Поиск первого элемента, содержащего текст:
    tagname:contains('text_value'):first-of-type
    Например:
    p:contains('Lorem ipsum'):first-of-type

14. Поиск элемента по началу текста:
    tagname[text^='text_value']
    Например:
    h1[text^='Welcome']

15. Поиск элемента по концу текста:
    Этот локатор не поддерживается в стандарте CSS.

16. Поиск элемента с пустым атрибутом:
    tagname[attribute_name='']
    Например:
    input[value='']

17. Поиск элемента по регулярному выражению:
    Этот локатор не поддерживается в стандарте CSS, но можно использовать его в XPath.

18. Поиск элемента по атрибуту, содержащему определенное значение:
    tagname[attribute_name*='attribute_value']
    Например:
    div[class*='header']

19. Поиск элемента по атрибуту, начинающемуся с определенной строки:
    tagname[attribute_name^='attribute_value']
    Например:
    input[name^='user_']

20. Поиск элементов по нескольким классам:
    tagname.classname1.classname2
    Например:
    div.header.container

21. Поиск элементов по атрибуту, заканчивающемуся на определенную строку:
    tagname[attribute_name$='attribute_value']
    Например:
    a[href$='.pdf']

22. Поиск элементов по атрибуту, содержащему список значений:
    tagname[attribute_name~='attribute_value']
    Например:
    li[class~='active']

23. Поиск элементов по атрибуту, не содержащему определенное значение:
    tagname:not([attribute_name='attribute_value'])
    Например:
    input:not([type='submit'])

24. Поиск элементов по атрибуту, который начинается с определенного значения и имеет минимальное значение:
    tagname[attribute_name^='attribute_value']:first-of-type
    Например:
    input[name^='user_']:first-of-type

25. Поиск элементов по атрибуту, который начинается с определенного значения и имеет максимальное значение:
    tagname[attribute_name^='attribute_value']:last-of-type
    Например:
    input[name^='user_']:last-of-type

26. Поиск элементов по атрибуту, который начинается с определенного значения и имеет определенный индекс:
    tagname[attribute_name^='attribute_value']:nth-of-type(index)
    Например:
    input[name^='user_']:nth-of-type(2)

27. Поиск элементов по атрибуту, который начинается с определенного значения и имеет нечетный индекс:
    tagname[attribute_name^='attribute_value']:nth-of-type(odd)
    Например:
    input[name^='user_']:nth-of-type(odd)

28. Поиск элементов по атрибуту, который начинается с определенного значения и имеет четный индекс:
    tagname[attribute_name^='attribute_value']:nth-of-type(even)
    Например:
    input[name^='user_']:nth-of-type(even)

29. Поиск элементов по атрибуту, который содержит значение, отличное от определенного значения:
 tagname[attribute_name!='attribute_value']
 Например:
 input[type!='hidden']

30. Поиск элементов по псевдоклассу "checked":
 hecked":
 tagname:checked
 Например:
 input:checked

31. Поиск элементов по псевдоклассу "not":
 tagname:not(selector)
 Например:
 input:not([type='submit'])

32. Поиск элементов по псевдоклассу "enabled":
 tagname:enabled
 tagname:enabled
 ed
 Например:
 button:enabled

33. Поиск элементов по псевдоклассу "disabled":
 tagname:disabled
 Например:
 button:disabled

34. Поиск элементов по псевдоклассу "empty":
 tagname:empty
 Например:
 p:empty

35. Поиск элементов по псевдоклассу "only-child":
 tagname:only-child
 Например:
 p:only-child

36. Поиск элементов по псевдоклассу "first-child":
 tagname:first-child
 Например:
 tagname:first-child
 Например:
 li:first-child

37. Поиск элементов по псевдоклассу "last-child":
 tagname:last-child
 Например:
 li:last-child

38. Поиск элементов по псевдоклассу "nth-child":
 tagname:nth-child(n)
 Например:
 li:nth-child(2)

39. Поиск элементов по псевдоклассу "nth-last-child":
 tagname:nth-last-child(n)
 Например:
 li:nth-last-child(2)

40. Поиск элементов по псевдоклассу "nth-of-type":
 tagname:nth-of-type(n)
 Например:
 li:nth-of-type(2)
