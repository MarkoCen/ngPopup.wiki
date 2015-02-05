## Options

Before using ngPopup, option must be defined in controller:

`<ng-pop-up option="ngPopupOptions"></ng-pop-up>`

    angular.module('app',function($scope){
        $scope.ngPopupOptions = {
            modelName : "myDialog",
            width : 100,
            height : 100,
            template: "<div>Hello World!</div>",
            templateUrl : "https://github.com",
            resizable : true,
            draggable : true,
            position : {
                top : 100,
                left : 100
            },
            title : "",
            hasTitleBar : true,  
            pinned : false,
            isShow : true,
            onOpen : function(){},
            onClose  : function(){},
            onDragStart : function(){},
            onDragEnd : function(){},
            onResize : function(){}
        }
    })

####`modelName`  
Type: string   
Used to define dialog's name, this property MUST BE SET in option. Then you can call dialog methods by `$scope.modelName.methodName(args)`

####`width`   
Type: number or string   
Set dialog's width (default 500), ngPopup supports width data two-way binding, you can do some thing like:  
`<input ng-model="ngPopupOptions.width">` or  
`$scope.ngPopupOptions.width = $scope.value`  
if you want to use percentage width, just pass a percentage string into it, like `width = "30%"`  
####`height`  
Type: number or string  
Set dialog's height (default 500), ngPopup also supports height data two-way binding  
if you want to use percentage height, just pass a percentage string into it, like `height = "30%"`  
####`template`  
Type: string  
HTML markup string, would be compiled by `$compile()`, as the contents of dialog   
If you set `template` and `templateUrl` properties at same time, both HTML markup would be compiled into dialog, templateUrl contents would be inserted after template contents. 
####`templateUrl`  
Type: string  
This is similar to template but the template is loaded from the specified URL asynchronously,  
If you set `template` and `templateUrl` properties at same time, both HTML markup would be compiled into dialog, templateUrl contents would be inserted after template contents.  
####`resizable`  
Type: boolean  
Determine if dialog is resizable  
####`draggable`  
Type: boolean  
Determine if dialog is draggable  
####`title`  
Type: string  
Set dialog title, title property supports two-way binding  
####`hasTitleBar`  
Type: boolean  
Determine if dialog has a title bar. this property supports angular two-way binding.  
it is useful when you want to create a modal or popup dialog without a title bar on it  
####`position`  
Type: object  
Set dialog position by `top` and `left` properties, ngPopup supports position data two-way binding.  
position is not accept percentage value.  
####`modal`  
Type: boolean  
Determine if dialog is modal or modeless, this feature currently is not available    
####`pinned`  
Type: boolean  
If pinned set to true, dialog would be have fixed position  
####`isShow`  
Type: boolean  
isShow is used to control dialog show/off, it supports two-way binding, actually `open()` and `close()` method  
just toggle this property  
####`onOpen`  
Type: function  
Specify the callback function on dialog opening  
####`onClose`  
Type: function  
Specify the callback function on dialog closing
####`onDragStart`  
Type: function  
Specify the callback function on starting drag dialog  
####`onDragEnd`  
Type: function  
Specify the callback function when dialog dragging end  
####`onResize`  
Type: function  
Specify the callback function when dialog resizing    