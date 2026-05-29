# 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Survey Form</title>
</head>
<body style="font-family: Arial; background-color: #c7ecee; margin: 0; padding: 40px;">

  <div style="width: 700px; margin: auto; background-color: white; padding: 30px; border-radius: 10px;">

    <h1 style="text-align: center;">Survey Form</h1>

    <p style="text-align: center;">
      Let us know how we can improve freeCodeCamp
    </p>

    <form>

      <div style="margin-bottom: 20px;">
        <label>Name:</label><br><br>
        <input type="text" placeholder="Enter your name"
          style="width: 100%; padding: 10px;">
      </div>

      <div style="margin-bottom: 20px;">
        <label>Email:</label><br><br>
        <input type="email" placeholder="Enter your email"
          style="width: 100%; padding: 10px;">
      </div>

      <div style="margin-bottom: 20px;">
        <label>Age:</label><br><br>
        <input type="number" placeholder="Age"
          style="width: 100%; padding: 10px;">
      </div>

      <div style="margin-bottom: 20px;">
        <label>Which option best describes your current role?</label><br><br>

        <select style="width: 100%; padding: 10px;">
          <option>Student</option>
          <option>Developer</option>
          <option>Designer</option>
        </select>
      </div>

      <div style="margin-bottom: 20px;">
        <label>
          How likely is that you would recommend freeCodeCamp to a friend?
        </label><br><br>

        <input type="radio" name="recommend"> Definitely <br><br>
        <input type="radio" name="recommend"> Maybe <br><br>
        <input type="radio" name="recommend"> Not Sure
      </div>

      <div style="margin-bottom: 20px;">
        <label>What do you like most in FCC?</label><br><br>

        <select style="width: 100%; padding: 10px;">
          <option>Select an option</option>
          <option>Projects</option>
          <option>Community</option>
          <option>Courses</option>
        </select>
      </div>

      <div style="margin-bottom: 20px;">
        <label>
          Things that should be improved in the future
        </label><br><br>

        <input type="checkbox"> Front-end Projects <br><br>
        <input type="checkbox"> Back-end Projects <br><br>
        <input type="checkbox"> Data Visualization
      </div>

      <button type="submit"
        style="padding: 12px 20px; background-color: teal; color: white; border: none; border-radius: 5px;">
        Submit
      </button>

    </form>

  </div>

</body>
</html>
