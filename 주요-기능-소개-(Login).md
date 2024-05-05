
# 📌 Login
### ✔️ 로그인
- 로그인 시 DB에 저장된 ID(email)와 PW를 가져와
사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용
- 로그인 성공 시 Session 생성 및 메인 페이지로 이동

### 💻 code
<details>
    <summary>CustomUserDetailsService</summary>

```ruby
@Service
class CustomUserDetailsService(val memberRepository: MemberRepository) : UserDetailsService {
    override fun loadUserByUsername(email: String): UserDetails {
        val member = memberRepository.findByEmail(email)
            .orElseThrow{ UsernameNotFoundException("User not found with email: $email")}
        //Optional 타입에서 객체가 비어있을 때 지정한 예외 사용할 수 있게 처리
        return User.builder()
            .username(member.email)
            .password(member.password)
            .authorities("ROLE_USER") //spring Security관례 기본적인 메소드가 ROLE_ 이렇게 설정
            // 그냥 USER해도 되나 hasAuthority 같은 메소드로 권한 검사해야함
            .build()
    }
}
```

</details>

***
### ✔️ PW 찾기
- 부가 설명

### 💻 code