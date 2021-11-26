1. Tổng quan:
Axios là một HTTP client được viết dựa trên Promises được dùng để hỗ trợ cho việc xây dựng các ứng dụng API từ đơn giản đến phức tạp và có thể được sử dụng cả ở trình duyệt hay Node.js.

2. install : `npm i axios`

3. Use 👍 

// ES2015 style import
import axios from 'axios';

// Node.js style require
const axios = require('axios');


4. Tạo một request với Axios

`axios({`
  `method: 'post',`
  `url: '/login',`
  `data: {`
    `user: 'test',`
    `lastName: 'test1'`
  `}`
`});`


or

`axios.post(`
  `'/products',`
  `{ name: 'Waffle Iron', price: 21.50 },`
  `{ options }`
`);`