# Edward Umaña

Desarrollador Full-stack especializado en el desarrollo de aplicaciones web con ReactJS/NextJS, Vue/Nuxt, Node.js y WordPress. Me enfoco en construir soluciones sólidas y mantenibles para problemas complejos, cuidando tanto la experiencia de usuario como la calidad del código, y me mantengo en constante actualización sobre las tecnologías y buenas prácticas de mi campo.

```javascript
const MySkills = () => {
    const skills = [
        "HTML",
        "CSS",
        "JavaScript",
        "TypeScript",
        "PHP",
        "Python",
        "WordPress",
        "ReactJS",
        "NextJS",
        "Vue",
        "Nuxt",
        "Node.js",
        "Strapi",
        "PostgreSQL",
        "Tailwind CSS",
        "SASS",
        "Figma"
    ];

    return (
        <div>
            <h2>Mis habilidades y tecnologías:</h2>
            <ul>
                {skills.map((skill, index) => (
                    <li key={index}>{skill}</li>
                ))}
            </ul>
        </div>
    );
}
 
export default MySkills;
```
