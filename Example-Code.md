## The mathematical formulas used in the application

### 1. JSon type in LocalStorage 

- Json type 단어장을 LocalStorage에 저장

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
### 2. Keyboard Event
- 키보드 이벤트 감지
      
      // Detect all keyboard event. 
          $(document).keydown(function(event) {			
      
          switch(event.keyCode) {
              case 17 : // Ctrl
                  shuffleBook();
                  break;
              case 32 : // Space bar. 
                  resetTest(); 
                  break; 
              case 37 : // Left arrow 
                  beforeWord(); 							
                  break;
              case 38 : // Up arrow
                  console.log("UP");				
                  break;
              case 39 : // Right arrow
                  afterWord(); 					
                  break;
              case 40 : // Down arrow
                  console.log("DOWN");				
                  break;															
          }		  
      });