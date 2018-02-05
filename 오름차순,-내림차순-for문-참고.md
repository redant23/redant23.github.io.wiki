
```javascript
function getMinSum(A,B){
    var answer = 0;

  var tmp = 0;
  console.log("bf_A : " + A);
  console.log("bf_B : " + B);

  // 내림차순
  for(var i=0; i<A.length; i++)
  {
    for(var j=i+1; j<A.length; j++)
    {
      if(B[i]<B[j])
      {
        tmp = B[j];
        B[j] = B[i];
        B[i] = tmp;
      }
    }
  }

  // 오름차순
  for(var i=0; i<A.length; i++)
  {
    for(var j=i+1; j<A.length; j++)
    {
      if(A[i]>A[j])
      {
        tmp = A[i];
        A[i] = A[j];
        A[j] = tmp;
      }
    }
  }

  console.log("st_A : " + A);
  console.log("st_B : " + B);

  for(var i=0; i<A.length; i++)
  {
    answer += (A[i] * B[i]);
  }

    return answer;
}

//아래 코드는 테스트를 위한 출력 코드 입니다.
var tA = [3, 1, 2], 
    tB = [6, 8, 5];

console.log(getMinSum(tA,tB));
```

