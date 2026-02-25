Solution for practicing algorithms
This exam includes 5 questions on algorithms and data structures. Please answer all the questions, where you must find efficient and clear solutions. Each question requires writing an algorithm.
Duration: 90 minutes
Question 1:
Given an array with both positive and negative values. Find the subarray that produces the maximum sum.
Answer 1:

//הפתרון הוא בהנחה שאם כל הערכים במערך הם קטנים או שווים לאפס התת מערך הוא ערך שלילי הכי גבוה או 0


void arrMax(int[] arrNumbers)
{
    int[] maxSubarray = new int[arrNumbers.Length];
    int max = 0, lastMaxInd = 0, startindex = 0, startmaxindex = 0;
    maxSubarray[0] = arrNumbers[0];
    for (int i = 1; i < arrNumbers.Length; i++)
    {
        if (maxSubarray[i - 1] + arrNumbers[i] < arrNumbers[i])
        {
            maxSubarray[i] = arrNumbers[i];
            startindex = i;

        }
        else
        {
            maxSubarray[i] = maxSubarray[i - 1] + arrNumbers[i];
        }
        if (maxSubarray[i] > max)
        {
            max = maxSubarray[i];
            lastMaxInd = i;
            startmaxindex = startindex;
        }
    }
   
    if (max == 0)
    {
        Console.WriteLine(arrNumbers.Max());
        return;
    }
    for (int i = startmaxindex; i <= lastMaxInd; i++)
    {
        Console.Write(arrNumbers[i]);
    }


}Question 2:
Design a data structure that supports the following three operations:
1. Set(key, val): Assign value `val` to the position `key`.
2. Get(key): Return the value found at position `key` (if exists).
3. SetAll(val): Assign value `val` to all keys.

Requirements:
• Each operation must run in O(1) time.
• Ensure that the Get operation always returns the last assigned value, even if a global `SetAll` has been performed.
Answer 2:
//תאור המבנה:
//טבלת גיבוב T הממומשת בשיטת השרשור.כאשר לכל key נשמר אוביקט ובו val & count
//משנה בשם setall  מסוג אוביקט המכיל val & count 
//משתנה מונה counter
//counter = 0_setAll.count = -1_

//מימוש הפעולות:
//Set(key, val)– 
//נכניס ל –T, אוביקט שהמפתח שלו זה key והערך בו יהיה val והcount  יהיה הערך שבמשתנה counter ו ונעלה את הערך במשתנה counter ב1_
//Get(key)– 
//נגש לאיבר עם המפתח key  אם אין כזה איבר נחזיר null  ואם יש אז נבדוק אם ערך הcount שלו גדול מערך הcount  שבמשתנה setall אם כן נחזיר את הערך val שבו ואם לא נחזיר את הערך שבמשתנה setall
//SetAll(val)– 
//נשנה את הערך במשתנה setall להיות val שקבלנו ואת הערך count להיות counter ונעלה את הcounter ב1

//זמני ריצה:
//Set(key, val) – הכנסה O(1) לעלות את הערך במשתנה counter O(1) למעשה= O(1)
//Get(key) =גישה ישירה רשימה + בדיקה במשתנה setall – הכל O(1) ובסה"כ: O(1)
//SetAll(val)– שינוי ערך המשתנה זה = O(1)
Question 3:
Given a linked list representing a sequence of numbers, we want to transform it into a non-decreasing sequence with as many elements from the original list as possible. Minimize the number of elements that need to be removed to maintain the non-decreasing order
Answer 3:
.

LinkedListNode<int> notDown(LinkedListNode<int> node)
{
    if (node == null)
        return null;

    int count = 0;
    LinkedListNode<int> tmp = node;
    while (tmp != null)
    {
        count++;
        tmp = tmp.Next;
    }
    LinkedListNode<int>[] arrLinkedList = new LinkedListNode<int>[count];
    tmp = node;
    for (int i = 0; i < count; i++)
    {
        arrLinkedList[i] = tmp;
        tmp = tmp.Next;
    }
    int[] arr = new int[count];
    for (int i = 0; i < count; i++)
        arr[i] = 1;
    int max =1,indexmax=0;
    for (int i = 1; i < count; i++)
    {
        max = 1;
        for (int j = 0; j < i; j++)
        {
            if (arrLinkedList[j].Value <= arrLinkedList[i].Value)
            {
                if (max < 1 + arr[j])
                {
                    max = 1 + arr[j];
                }
            }
        }
       
        arr[i] = max;
        if (arr[i] >= arr[indexmax])
        {
            indexmax = i;
        }
    }

    List<int> indices = new List<int>();

    int lastValue = arrLinkedList[indexmax].Value;
    int currentLength = arr[indexmax];

    indices.Add(indexmax);

    for (int i = indexmax - 1; i >= 0; i--)
    {
        if (arr[i] == currentLength - 1 && arrLinkedList[i].Value <= lastValue)
        {
            indices.Add(i);
            lastValue = arrLinkedList[i].Value;
            currentLength--;
        }
    }

    LinkedList<int> newList = new LinkedList<int>();
    indices.Reverse();
    foreach (int i in indices)
    {
        newList.AddLast(arrLinkedList[i].Value);
    }


    return newList.First;

}
Question 4:
Given an array and a number `X`, find how many subarrays in the array have a sum of exactly `X`.
Answer 4:
 int SubarraysSumX(int[] arr, int X)
{
    Dictionary<int, int> counts = new Dictionary<int, int>();
    counts[0] = 1;

    int currentSum = 0;
    int totalSubarrays = 0;

    foreach (int num in arr)
    {
        currentSum += num;

        if (counts.ContainsKey(currentSum - X))
        {
            totalSubarrays += counts[currentSum - X];
        }

        if (counts.ContainsKey(currentSum))
            counts[currentSum]++;
        else
            counts[currentSum] = 1;
    }

    return totalSubarrays;
}



Question 5:
Given `N` surprise eggs, each containing either a toy, a sticker, or both. It is known that there are `T` toys and `S` stickers. Determine the minimum number of eggs that need to be taken to ensure we have at least one egg with a toy and one with a sticker.
Answer 5:

//נבדוק בN-min(t,s)+1
