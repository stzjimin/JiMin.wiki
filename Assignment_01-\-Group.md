# Group 클래스  
그룹에 대한 정보들을 관리하는 클래스입니다.  
하나의 그룹은 Player의 Vector배열이 되고 이를 Array배열로 묶어서 그룹들을 관리합니다.  
사용자가 입력한 점수에 맞추어 그룹을 정렬하는것과, 지정된 번호에 맞는 그룹을 반환하는 등의 관리를 맡아서 합니다.  
  
## 변수  
_groups : Array배열이며 모든 그룹들이 이 배열에 포함되어있습니다.  
_playerCount : 데이터에서 입력받은 플레이어의 숫자입니다.  
_groupCount : 그룹의 총 개수를 나타내는 상수입니다.  
  
## 함수  
### Group(생성자)  
Group클래스의 생성자입니다.  
Group객체는 생성될 때 _groupCount의 수만큼 [Player](https://github.com/stzjimin/JiMin/wiki/Assignment_01-%5C--Player)의 Vector배열을 생성하고 _groups에 push해줍니다.  
  
### getGroup  
인자로 받아온 번호에 맞는 그룹을 반환해줍니다.  
인자로 넘어온 groupNum이 0이면 _groups[0]을 반환해주는 방식입니다.  
  
### sortGroup  
인자로 받아온 [Player](https://github.com/stzjimin/JiMin/wiki/Assignment_01-%5C--Player)의 _score의 차에 대한 절대값을 기준으로 각각으 그룹을 정렬합니다.  
이때 인자로 받아오는 [Player](https://github.com/stzjimin/JiMin/wiki/Assignment_01-%5C--Player)객체는 사용자가 입력한 점수로 만들어진 객체입니다.  
따라서 사용자의 입력에 맞춰서 그룹들이 정렬되며 이는 출력 시 해당점수에서 가까운 점수순으로 출력하게 하기 위함입니다.  
  
### setGroup  
데이터파일로 읽어들인 정보(String들이 저장된 Array배열)를 토대로 Player객체들을 생성하며 각각 알맞은 그룹으로 추가시켜줍니다.  
데이터파일에서 읽어들인 한줄의 문자열을 ','로 분할하여 정확한 정보를 얻어냅니다.  
그 후 생성된 Player객체를 추가시켜줄 때에는 inputPlayer함수를 이용하여 알맞은 그룹을 찾아서 추가시킵니다.  
  
### inputPlayer  
인자로 받아온 [Player](https://github.com/stzjimin/JiMin/wiki/Assignment_01-%5C--Player)객체를 적절한 그룹에 배치하기위한 함수입니다.  
해당 객체의 _score값을 토대로 알맞은 그룹번호를 추출한 후 해당 그룹에 추가시켜줍니다.  
