
```javascript

//오름차순
var A = [4,8,6,2,3,9,5,7,1,10];

  var asc = 0;
  for( var i = 0; i < A.length; i++ ){
    for(var j = i + 1; j < A.length; j++ ){
      if( A[i] > A[j] ){
        asc = A[j];
        A[j] = A[i];
        A[i] = asc;
      }
    }
  }

console.log(A);

//내림차순
var B = [1,3,8,2,6,9,4,5,10,7];

var des = 0;
  for( var i = 0; i < B.length; i++ ){
    for( var j = i + 1; j < B.length; j++ ){
      if( B[i] < B[j] ){
        des = B[j];
        B[j] = B[i];
        B[i] = des;
      }
    }
  }

console.log(B);

```