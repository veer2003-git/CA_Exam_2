# CA Lab Test — Q2: Serving Pages with Express

## Task

Using Express, create a server with two routes:
- `GET /` → respond with the HTML `<h1>Home Page</h1>`
- `GET /about` → respond with the HTML `<h1>About Page</h1>`

Listen on port `4000`.




use school
db.students.insertOne({
    name: 'Alex',
    age: 21,
    grade: 'A'
})
db.students.insertMany([
    { name: 'Ravi', age: 22, grade: 'B' },
    { name: 'Sara', age: 20, grade: 'A' },
    { name: 'Mina', age: 23, grade: 'C' }
])
db.students.find()
db.students.find({ grade: 'A' })
db.students.find({ age: { $gt: 20 } })
db.students.find({
    grade: { $in: ['A', 'B'] }
})db.students.deleteMany({ grade: 'C' })
db.students.findOne({ name: 'Sara' })
db.students.updateOne(
    { name: 'Ravi' },
    { $set: { grade: 'A' } }
)
db.students.updateMany(
    {},
    { $inc: { age: 1 } }
)
db.students.updateOne(
    { name: 'Alex' },
    { $push: { skills: 'React' } }
)
db.students.updateOne(
    { name: 'Alex' },
    { $unset: { skills: '' } }
)
db.students.deleteOne({ name: 'Mina' })
db.students.deleteMany({ grade: 'C' })