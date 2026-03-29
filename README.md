# assignmentt
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Boolean Assignment</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

<div class="container text-center mt-5">
    <h1>Assignment</h1>

    <!-- Inputs -->
    <div class="row justify-content-center mt-4">
        <div class="col-3">
            <input type="text" id="input_1" class="form-control" placeholder="Input 1">
        </div>

        <div class="col-3">
            <input type="text" id="input_2" class="form-control" placeholder="Input 2">
        </div>
    </div>

    <!-- Button -->
    <div class="row justify-content-center mt-3">
        <button class="btn btn-primary col-2" id="btn_check">
            Boolean Value
        </button>
    </div>

    <!-- Result -->
    <div class="row justify-content-center mt-4">
        <div id="result">Result</div>
    </div>
</div>

<script>
let input_1, input_2, result;

document.getElementById("btn_check").onclick = function () {

    input_1 = document.getElementById("input_1").value;
    console.log("input_1 =", input_1, "type:", typeof input_1);

    input_2 = document.getElementById("input_2").value;
    console.log("input_2 =", input_2, "type:", typeof input_2);

    result = (input_1 === input_2);

    console.log("Result =", result, "type:", typeof result);

    document.getElementById("result").textContent = result;
};
</script>

</body>
</html>
