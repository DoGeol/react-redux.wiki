react-redux
뷰 레이어 바인딩 도구
리엑트 컴포넌트에서 리덕스를 사용할 때 복잡한 작업을 해줌

Provider
컴포넌트에서 리덕스를 사용할 수 있도록 제공
하나의 컴포넌트임


connect([...options])
컴포넌트를 Redux에 연결하는 함수를 반환한다.

connect()(Counter)
store에 연결된 새로운 컴포넌트 클래스가 반환됨
옵션이 없으면 this.props.store로 접근가능


옵션 

connect(
 [mapStateToProps], 
 [mapDispatchToProps],
 [mergeProps],
 [options]
)

처음 3개는 함수형태의 parameter
mapStateToProps는 state를 parameter로 가진 함수이며 State를 해당
콤포넌트의 props로 전달해줌

mapDispatchToProps는 dispatch를 parameter로 가진 함수이며 dispatch를 해당
콤포넌트의 props로 전달해줌
