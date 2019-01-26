[Angular Basic (Vietnamese)](https://www.youtube.com/watch?v=1MOFT2_-NII&list=PLRhlTlpDUWsw70vZAkJgALJ1yhgYsqDGx)

# Bài 1: Giới thiệu
Lộ trình thiết kế web app sử dụng AngularJS làm front-end
Elements
Giải thích khái niệm

Download and install:
Có thể down file js trên web hoặc copy CDN paste vào web là được
Website: https://angularjs.org

Nếu down file thì chỉ cần copy bản angular.js và angular.min.js thôi.
Angular.js hiển thị lỗi rõ ràng hơn bản min

Muốn cho biết phần tử nào trong page được phép sử dụng Angular thì ghi "ng-app"
VD `<body ng-app>`; `<div ng-app>`; ...

Data-binding: `10 + 20 = {{ 10 + 20 }}`

# Bài 2: Giới thiệu về modules và controllers

In script.js file: 
`//Create a module
var myApp = angular.module('myModule', []);
myApp.controller('myController', myController);
function myController($scope) {
    $scope.message = "Angular JS Application";
}`

In html file, Add script location
Và view từ main thông qua ng-controller, remember to mention ng-app in html with the module name
`<html ng-app="myModule">
<body ng-controller="myController">
<div >
{{message}}
</div>
</body>`

Or you can write like this for short
`//Create a module
var myApp = angular.module("myModule",[]);
myApp.controller("myController",function($scope){
$scope.message="Angular JS Application";
});`

# Bài 3: Binding từ Controller ra View

`myApp.controller('myController2', function ($scope) {
    var employee = {
        FirstName: "Mark",
        LastName: "Smith",
        Gender: "Male"
    }
    $scope.employee = employee;
});`


Truy cập từ main
<div ng-controller="myController2">
        First Name : <input type="text" ng-model="employee.FirstName"/><br/>
        First Name: {{employee.FirstName}}
</div>

Chú ý viết đúng từ để reference

Chú ý không cần dấu {{…}} và sử dụng ng-model
Thay đổi ngay lập tức giá trị của var (thông qua textbox)

Có thể rút gọn như sau


Thông thường người ta tách ra để dễ nhìn hơn

# Bài 4: Tìm hiểu về $scope và $rootScope 
$scope: 
Nhiệm vụ giao tiếp giữa controller và view, chứa thông tin của model
Trong AngularJS bao gồm:


Trong một ứng dụng có nhiều Controller và $scope khác nhau

myApp.controller('myController', function ($scope) {
    $scope.name = 'Lisa';
    $scope.sayHello = function () {
        $scope.name = "Hello " + $scope.name;
    }
});

<input type="text" ng-model="name" />
        <button ng-click="sayHello()">Click</button>
        <div> {{name}}</div>

Displayed: 'Lisa' -> Retype sth ->  Click -> 'Hello Lisa'

$rootScope
Like global var and $scope is local var

Scope bên trong có thể ghi đè scope bên ngoài (controller)
Scope bên ngoài có thể bao cả bên trong (trong trường hợp bên trong k define scope) 

# Bài 5-6 : Directive
Popular built-in directives:


Ng-app: initiate AngularJS
Ng-init: = constructor in OOP
Ng-model: connect data and html (input,select,textarea)

Example of ng-init:
<div ng-controller="directiveCtrler" ng-init="DemoMsg = 'Demo Directive message'">
        {{DemoMsg}}
</div>
Still need initialize the controller in script, but no need for var DemoMsg (even if initial by $scope, it wouldnt show)

Create your own directive:
myApp.controller('directiveCreated',[ function () {
}])
    .directive('welcomeText', function () {
        return {
            template: '<h4>Welcome to AngularJS!</h4>'
        };
    });

Can NOT have dash "-" in directive name (scriptfile) . Instead, camelCapital to separate
Called in main: (use dash if you have camelCapital in directive)

<div ng-controller="directiveCreated" ng-init="DemoMsg = 'Demo Directive message'">
        <div welcome-text></div>
</div>

templateUrl : 'filename.html' to call a html file (dont need to add angular cdn in the referenced file)

Repeat directive
	<div ng-controller="nestedRepeatController">
	<ul>
ng-init	<li ng-repeat="country in countries" ng-init="parentIndex = $index">
$index	{{country.name}} - Index {{$index}}
	<ul>
child	<li ng-repeat="city in country.cities">
parentindex	{{city.name}} - Index {{$index}} - Parent Index - {{parentIndex}}
$parent.$index (another way)	</li>
	</ul>
	</li>
	</ul>
	</div>

# Bài 7: Click event Handler
 $scope.increaseLike = function (technology) {
        technology.Likes++;
        technology.Minus = technology.Likes - technology.Dislikes;
    }

    $scope.increaseDislike = function (technology) {
        technology.Dislikes++;
    }

Trong đó, Likes, Dislike là những thuộc tính của var đã cho trước

<button ng-click="increaseLike(technology)">Like</button>
<button ng-click="increaseDislike(technology)">Dislike</button>

# Bài 8: Filters

Syntax: {{myString|filter}}
{{ lastName | uppercase}}

.js: $scope.limitRow = 2;
.html: <tr ng-repeat="employee in employees | limitTo: limitRow">
Can have an input for easy change the limit
Show: <input type="number" ng-model="limitRow">

Create your own filter
myApp.filter('statusFilter', function () {
        return function (input) {
            if (input)
                return 'Active';
            else
                return 'Blocked';
        }
    })

Input is a random var parameter in this custom filter

In .html file: <td>{{employee.status | statusFilter }}</td>

# Bài 9: Sắp xếp / OrderBy
Syntax: {{expression | orderBy: expression : reverse}}
Ng-repeat = "employee in employees | orderBy: ' + salary'"} //increase of salary(number)
Ng-repeat = "employee in employees | orderBy: ' name':false"} //name ASC

Custom the order by dropdown list:
.hmtl file:
<select ng-model="sortColumn">
            <option value="name">Name ASC</option>
            <option value="-name">Name DSC</option>
            <option value="dob">DOB ASC</option>
            <option value="-dob">DOB DSC</option>
            <option value="salary">Salary ASC</option>
            <option value="-salary">Salary DSC</option>
        </select>

<tr ng-repeat="employee in employees | orderBy:sortColumn">

.js file: $scope.sortColumn = 'name'; (same location as limitRow, only need this line for other order types)

# Bài 10: Click Event Handler Table Header
Thực tế thì sử dụng những cách khác gọn hơn

Bài sử dụng: ng-class, reverse, orderBy

.js file:

//header click table event
        $scope.reverse = false;

        $scope.sortData = function (column) {
            if ($scope.sortColumn === column)
                $scope.reverse = !$scope.reverse;
            else
                $scope.reverse = false;
            $scope.sortColumn = column;
        }

        $scope.getSortClass = function (column) {
            if ($scope.sortColumn === column) {
                return $scope.reverse ? 'arrow-up' : 'arrow-down';
            }
        }

.css file: Phần này để tạo dấu mũi tên ở cuối cột được chọn để sort

/*Table Header Click Event Style*/
/*This class displays the UP arrow*/
.arrow-up {
    width: 0;
    height: 0;
    border-left: 5px solid transparent;
    border-right: 5px solid transparent;
    border-bottom: 10px solid black;
    display: inline-block;
}
/*This class displays the DOWN arrow*/
.arrow-down {
    width: 0;
    height: 0;
    border-left: 5px solid transparent;
    border-right: 5px solid transparent;
    border-top: 10px solid black;
    display: inline-block;
}

.html file: bỏ phần dropdown ở bài trước

<td ng-click="sortData('name')">Name <div ng-class="getSortClass('name')"></div></td>
<td ng-click="sortData('dob')">DOB <div ng-class="getSortClass('dob')"></div></td>
                    <td ng-click="sortData('salary')">Salary <div ng-class="getSortClass('salary')"></div></td>
                    <td ng-click="sortData('gender')">Gender <div ng-class="getSortClass('gender')"></div></td>
                    <td ng-click="sortData('status')">Status <div ng-class="getSortClass('status')"></div></td>

<tr ng-repeat="employee in employees | orderBy:sortColumn:reverse">

# Bài 11: Lọc dữ liệu bằng Filter
Tạo một ô tìm kiếm bằng xâu chữ đơn giản

 //search filter
        $scope.searchFilter = '';

Search: <input type="text" ng-model="searchFilter"/>   

<tr ng-repeat="employee in employees | orderBy:sortColumn:reverse | filter:searchFilter">

# Bài 12 : ng-hide và ng-show
Ẩn hiện một đối tượng
Giá trị true false

Trong .js file: 
//hide salary (Default setting)
        $scope.hideSalary = false;

Trong .html file:
<input type="checkbox" ng-model="hideSalary"/> Hide salary

Thể hiện cả hai directive ng-hide và ng-show để thấy sự khác biệt

Phần header
'<td ng-hide="hideSalary" ng-click="sortData('salary')">Salary <div ng-class="getSortClass('salary')"></div></td>
 <td ng-show="hideSalary" ng-click="sortData('salary')">Salary <div ng-class="getSortClass('salary')"></div></td>'

Phần body
'<td ng-hide="hideSalary">{{employee.salary | currency}}</td>
<td ng-show="hideSalary">xxxxxxx</td>'

Như vậy, dù trên UI chỉ thấy một cột thay đổi giá trị bên trong từ số thành dãy "xxxxxx" nhưng thực chất là hai cột được tạo.
Việc này có thể ứng dụng cho việc show giá tiền discount trên web bán hàng

