# Java-script-Functions
JAVA SCRIPT FUNCTIONS
<!DOCTYPE html>
<html>
    <body>
        <h2>JavaScript Functions</h2>
        <p>Finding the largest number.</p>
        <p id = "dettol"></p>
        <script>
            function myDeto(){
                let max = -Infinity;
                for(let i = 0;i<arguments.length;i++){
                if(arguments[i]>max){
                    max = arguments[i];
                }
            }
            return max;
        }
        document.getElementById("dettol").innerHTML=myDeto(4,5,6)
        
        </script>
    </body>
</html>
