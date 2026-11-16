
<form>
  <fieldset>
    <legend>Đăng kí môn thi tốt nghiệp</legend>
    <label for="hoten">Họ và tên:</label>
    <input id="hoten" type="text"><br><br>
    <label for="cccd">CCCD:</label>
    <input id="cccd" type="number"><br><br>
    <label for="ns">Ngày sinh:</label>
    <input id="ns" type="date"><br><br>
    <label>Giới tính:</label>
    <input type="radio" name="gt"> Nam
    <input type="radio" name="gt"> Nữ<br><br>
    <label>Môn thi:</label><br>
    <input type="checkbox"> Toán
    <input type="checkbox"> Ngữ văn
    <input type="checkbox"> Ngoại ngữ<br><br>
    <label for="tohop">Tổ hợp</label>
    <select id="tohop" name="tohop">
      <option value="khtn">Khoa học tự nhiên</option>
      <option value="khxh">Khoa học xã hội</option>
    </select><br><br>
    <input type="submit" value="Gửi thông tin">
  </fieldset>
</form>