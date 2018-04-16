## The mathematical formulas used in the application

### 1. LocalStorage 

- 로컬스토리지. 

      if(localStorage.getItem("book")) {		
          book = JSON.parse(localStorage.getItem("book"));
          bookArray = Object.values(book); 
			
          console.log("Bring book from localstorage.");
          
      }else {
          book = new Object();			
          localStorage.setItem("book", JSON.stringify(book));
			
          console.log("Make new book.");
      }		

***
### 2. Standard Deviation
- 진폭의 평균 값이 유사한 그래프 사이의 구분을 짓기 위해 표준편차(Standard Deviation)이 사용됩니다. 계단 오르내리기와 걷기 사이의 모션 인식을 구분할 때 활용됩니다. z축 가속도 센서의 표준편차 값이 큰 경우 걷기로 동작을 인식했습니다. 

      /**
       * 표준 편차 값을 반환한다.
       * @param list 진폭 값을 가지는 리스트.
       * @param average 진폭 평균 값.
       * @return (int type) 진폭의 표준 편차.
       */
       public int getStandardDeviation(final List<Integer> list, final int average){
          float standardDeviation = 0;

          for(int i=0; i<list.size(); i++){
              standardDeviation += (list.get(i) - average) * (list.get(i) - average);
          }
          if(list.size() != 0){
              standardDeviation = standardDeviation / (list.size() - 1);
          }

          standardDeviation = (float) Math.sqrt((double)standardDeviation);
          standardDeviation = (float) Math.sqrt((double)standardDeviation);

          return (int)standardDeviation;
      }

