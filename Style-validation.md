1. install classnames library : `npm i classnames`

2. using function classnames() for validate

`<input name= "projectName" className={classnames("myclass" , {"myError": errors.projectName})} />`

3. Display message error: 

`{errors.projectName && (`
`<div className="my-invalid">{errors.projectName}</div>`
`)}`