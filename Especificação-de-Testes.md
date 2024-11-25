## Testes de Unidade
- **Tecnologia:** JUnit 5
- **Cobertura:** 85% do código.

### Exemplo de Teste
Classe: `JudocaTest.java`
```java
@Test
public void testCriarJudoca() {
    Judoca judoca = new Judoca("Lucas", 25);
    assertEquals("Lucas", judoca.getNome());
    assertEquals(25, judoca.getIdade());
}