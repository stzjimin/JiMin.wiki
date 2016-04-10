# IOManager 클래스  
파일입력을 담당하는 클래스입니다.  
문자열 한줄당 String형태로 하여 전체문장을 Array배열로 가지고있게됩니다.  
한줄씩 읽는 방법은 [FileStreamWithLineReader](https://github.com/stzjimin/JiMin/wiki/Assignment_01-%5C-FileStreamWithLineReader)클래스를 사용하게 됩니다.  
  
## 변수  
_dataFile : 데이터파일의 경로  
_dataStream : 파일의 파일스트림  
_data : 데이터파일의 문장을 한줄당 String형태로 만들어서 보관하는 Array배열  
  
## 함수  
### IOManager(생성자)  
IOManager클래스의 생성자이며 객체가 생성될 때 앱의위치를 파일의 위치로 잡아줍니다.  

### readDataFile  
인자로 받아온 파일명으로 앱의 위치에 있는 해당 이름의 파일을 열게됩니다.  
파일은 한줄당 String형태로 저장되어 _data에 차례로 push가 됩니다.  
파일에 대한 정보를 모두 가져왔다면 파일을 다시 닫아줍니다.  
