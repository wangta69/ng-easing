> [!NOTE]
> **This repository has been moved to a monorepo.**
> All future development, issues, and Angular 22+ updates for `ng-easing` are maintained at:
> 👉 **https://github.com/wangta69/ng-npms/tree/master/projects/ng-easing**
>
> *(이 저장소는 모노레포로 통합되었습니다. 최신 소스 및 이슈는 위 링크에서 관리되며, npm 패키지 설치 방법 `npm install ng-easing`은 기존과 동일합니다.)*
> 
# ng-easing
Ease Animation for angular [Tested for angular6]

## Installation
```
npm install ng-easing
```

## How to use

### imports

#### app.module.ts
```
import { NgEasingService } from 'ng-easing';
@NgModule({
  providers: [NgEasingService]
})
```
#### app.component.ts
```
import { NgEasingService } from 'ng-easing';

constructor(protected easeSvc: NgEasingService) {
}

this.easeSvc.anmaionStart({'duration': 10000, 'from': 0, 'to': 6800, 'ease': 'easeInQuart', 'delay': 0}, (v) => {
  console.log(v);
  document.getElementById('sampleDiv').style.transform = 'rotate('+ v +'deg)'
 },
  function(v) {
      console.log('anmateDone at :' + v);
  });
```

```
anmaionStart(params, onUpdate, onComplete);
params Object {duration, from, to, ease, delay}
duration : milisecond
ease: refer ease Sample below
delay : milisecond (optional)
onUpdate : CallBackFunciton;
onComplete:  CallBackFunciton;
```

#### ease Sample
##### linear: no easing, no acceleration
##### easeInQuad: accelerating from zero velocity
##### easeOutQuad: decelerating to zero velocity
##### easeInOutQuad: acceleration until halfway, then deceleration t) * t; },
##### easeInCubic: accelerating from zero velocity
##### easeOutCubic: decelerating to zero velocity
##### easeInOutCubic: acceleration until halfway, then deceleration
##### easeInQuart: accelerating from zero velocity
##### easeOutQuart: decelerating to zero velocity
##### easeInOutQuart: acceleration until halfway, then deceleration
##### easeInQuint: accelerating from zero velocity
##### easeOutQuint: decelerating to zero velocity
##### easeInOutQuint: acceleration until halfway, then deceleration
##### easeInElastic: elastic bounce effect at the beginning
##### easeOutElastic: elastic bounce effect at the end
##### easeInOutElastic: elastic bounce effect at the beginning and end
